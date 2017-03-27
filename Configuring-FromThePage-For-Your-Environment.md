

1)  Edit config/environments/production.rb
change:
Rails.application.routes.default_url_options[:host] = 'fromthepage.com'
to reflect your server hostname -- URLs in status emails will use this for creating links to your server.