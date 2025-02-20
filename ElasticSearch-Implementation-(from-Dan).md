# Overview

The goal of this effort was to setup an external search engine for Fromthepage to utilize as an alternative option to database powered search.  Upon review of several pricing options, Elasticsearch was selected as the engine of choice to be hosted via ElasticCloud's offerings.

After reviewing the current database schema and existing search functionality, configuration was crafted to support Fromthepage search on top of Elasticsearch.  Once configuration was ready, modifications were made to the application itself to support indexing and search of requested data types.

# Why?

What does an external search solution provide that can improve an application:

- Eases workload on database
- Support for more complex queries
- Results sorted by highly customizable relevance score
  - Good base for experimenting with vector scoring down the line
- Multilingual support
- Expanded customization of indexed data and what gets searched
  - Synonym/Stopword support
  - Tokenizer customization
  - Custom pipelines

# Index Configuration and Schema

The first step to setting up Elasticsearch was reviewing the existing database schema and creating configuration files for the new indices.

The new configuration files for Elasticsearch are provided as follows:

## Main Schema
- /lib/elastic/schema/template.json
  - A shared template that all indexes use for common configuration
- /lib/elastic/schema/collection.json
  - The schema for the Collection data type
- /lib/elastic/schema/page.json
  - The schema for the Page data type
- /lib/elastic/schema/user.json
  - The schema for the User data type
- /lib/elastic/schema/work.json
  - The schema for the Work data type

## Optional Pipelines and Scripts
- /lib/elastic/scripts/multilingual\_content.painless
  - Example painless script for setting multilingual fields based on a src field
- /lib/elastic/pipelines/multilingual.json
  - Example of multilingual pipeline, utilizes `multilingual_content` painless script

## Notes

The schema is currently configured to be as light as possible.  It only stores indexed data with limited `_source` fields from the original document.  A search will return doctypes and ID's which are then inflated by the database.

# Tasks and Libraries

Once the configuration is established, it needs to be sent to Elasticsearch.  To do this, utilize the following:

## Libraries
- /lib/elastic\_util.rb
  - This provides helper functions for syncing configuration to Elastic in addition to functions that help generate queries for cross collection search. This also provides the "inflation" logic to create Rails ActiveRecord objects from database IDs. 

## Tasks
- /lib/tasks/elasticsearch\_permission\_sync.rake
  - Provides new rake task for syncing data changes to Elastic
    - es\_sync: Sync permission changes and page updates to Elastic 

- /lib/tasks/elasticsearch\_setup.rake
  - Provides new rake tasks for setting up a fresh Elastic instance
    - es\_reset: Delete any previously synced configuration/indexes
    - es\_init: Push all configuration and create new indexes
    - es\_reindex: Reindex all content (Collections\Pages\Users\Works)

# Application Modifications

After syncing configuration with Elasticsearch and indexing all content we're ready to search.  The models for Collection\Page\User\Work were modified respectively with new functions:

- as\_indexed\_json
  - Generates json payload to be sent into Elasticsearch during indexing
- es\_match\_query
  - Generates the main query for the particular model type with access control
- [after\_save] upsert\_elastic
  - After save hook that provides delta updates to elastic
- [after\_destroy] delete\_elastic
  - After delete hook that deletes data from elastic

The legacy search for `new_landing_page` has been completely replaced by a tabbed interface driven by new partials under `app/views/elastic`.  The searches powered by the `search_attempt` model have been reconfigured to route to `new_landing_page` if `ELASTIC_ENABLED` is set. 

## Configuration Variables

The following new variables are available for configuration inside of `config/initializers/01fromthepage.rb`

- `ELASTIC_ENABLED`: Enable Elastic search for the application
- `ELASTIC_CLOUD_ID`: Your Elastic cloud ID
- `ELASTIC_API_KEY`: Your secret API key that has permissions to read/write to ES
- `ELASTIC_SUFFIX`: Suffix added to index names to aid in development

## Changes and New Code

### Changes

 - `DashboardController::new_landing_page` has been changed to query Elasticsearch if `ELASTIC_ENABLED` is set.
 - `Display::paged_search` has been changed to redirect to `new_landing_page` to utilize the new partials if `ELASTIC_ENABLED` is set.

### New Code

- New partials under `app/views/elastic`
  - These handle the tabbed results rendering of Elastic search results
- New model concern `ElasticDelta`
  - Rolls out update/delete events to Elastic for associated models
- New model concern `ElasticDeltaWorks`
  - Specialized concern that marks work for a permissions update if `is_public` set to true.

## Access Control

Access control is driven by the following factors:

- If the data type is part of a collection marked `is_public` then access is allowed
- If the data type belongs to a docset marked public then access is allowed
- If the user owns the collection then access is allowed
- If the user is part of the collection collaborators access is allowed
- If the user is part of the document set collaborators access is allowed

### Considerations

The max term count for a terms query is 65,536 by default.  The current cardinality of collaborations should be no issue but if someone ever starts to push the limit memory problems may surface.

I've strived to make access control as light on the index as possible.  An alternative is indexing all users that have permissions to each document then filtering only by that.  In any case there is potential for drift without writing a separate indexer or setting up rolling indexes.

### Drift and Page Updates

The delta hooks previously described handle basic CRUD events, but do not handle cases where permission levels change.  If the privacy settings are changed on a collection/docset level then all associated content needs to be reindexed.  This is currently handled by the `elasticsearch_permission_sync` rake task.  This task was originally designed for handling drifting permissions but page updates have been moved here as well to take load off ES during times of heavy transcription.

# Setup

## Getting Started

To roll out Elastic compatibility on an existing Fromthepage instance you should first set the `ELASTIC_CLOUD_ID`, `ELASTIC_API_KEY` and `ELASTIC_SUFFIX` values while keeping `ELASTIC_ENABLED` set to false for the time being.  Once you have the variables set you can kick off the following rake tasks:

- `bin/rake fromthepage:es_reset` (Optional to reset existing configuration) 
- `bin/rake fromthepage:es_init`
- `bin/rake fromthepage:es_reindex` (A full reindex will take several hours, maybe run inside screen)
- `bin/rake fromthepage:es_rollover`
  - This will setup the main index aliases that the application uses for search.  By changing your `ELASTIC_SUFFIX` you can stage changes then run this command when you're ready to roll them out.

Once the reindex task completes you can configure the sync task(`bin/rake fromthepage:es_sync`) to run in cron at whatever interval suits you.  Optionally you can setup a minimal daemon that runs the task on repeat, both approaches are supported.

At this point you can set `ELASTIC_ENABLED` to true.

# FAQ
- What's `ELASTIC_SUFFIX` do?
  - This constant appends an identifier to all index names created by `elasticsearch_setup.rake`.  This helps prevent developers from accidentally wiping out the production index, but can also prove useful for future maintenance/relevance tasks.  You can index data to many different suffixes but only one is actively used by the application at a time.  The active alias names are managed by the `es_rollover` task, which will apply the suffix in your current environment as the active index.

- How do I change how data gets indexed?
  - Look inside of `lib/elastic/schema/template.json` for analysis configuration and specific analyzers.  Here you can modify the existing config or craft completely new behavior during indexing/query time.

- How do I change what data gets searched for each type?
  - Make any desired changes to the Elastic schema then update the `as_indexed_json` and `es_match_query` methods of the associated model to populate the data.

- The order of documents doesn't seem right to me
  - By default, the order of documents is determined by the relevance score calculated by Elasticsearch.  This is currently done by a `simple_query_string` crafted inside `es_match_query` against all the searchable fields in the document.  You can shift the weights of individual fields here or add additional query clauses to weight matches differently.

- Where is the general weighting of different document types configured?
  - The weighting is configured using `indices_boost` on the main query generated inside `ElasticUtil::gen_query`. 

- I'm searching for something I know exists but it's not coming back
  - This could be due to access control restricting the document, but if that's ruled out it's likely an issue with the analysis configuration.  You can send problematic query terms into `[elastic]/[index_name]/_analyze` to see how Elastic is parsing out data. See [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-analyze.html) for more detail.

- I made changes to Elastic's config and I want to roll them out
  - Any changes to the index configuration requires a full reindex.  This can be accomplished by running `es_reset`, `es_init`, `es_reindex` again. If you're utilizing a new `ELASTIC_SUFFIX` be sure to run `es_rollover` to update the active alias when you're ready.

- How do I handle users making changes while I'm preparing a new staging index to be rolled over to production?
  - Manually roll the timestamp in `index-state.json` back to roughly the time you kicked off your reindex.  The delta indexer will pick up the changes the next time it runs.


