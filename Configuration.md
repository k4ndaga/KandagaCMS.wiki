## Configuration

### Generate Public-Key (**without password**)
```
/usr/bin/ssh-keygen -t rsa -b 4096 -C "kandagacms.io@gmail.com" -f $HOME/.ssh/id_rsa -q -N "";
```

### Rails Configuration
1. Clone this repository

#### Amazon Web Service (AWS) 
2. Configure AWS at `config/aws.yml`
```yaml
default: &default
  access_key_id: '[access_key_id]'
  secret_access_key: '[secret_access_key]'
  bucket: '[bucket_name]'
  revision: '0.0.10.6'

  region: '[aws_region]'
  account: '[account_id]'
  input_bucket: '[input_bucket]'
  output_bucket: '[output_bucket]'
  pipeline_id: '[pipeline_id]'

development:
  <<: *default

staging:
  <<: *default

production:
  <<: *default
```

#### CMS Configuration
3. Configure CMS Application at `config/application.yml`
```
default: &default
  CMS_NAME: 'KandagaCMS'
  CMS_KEY: 'KANDAGA_2017_12'
  CMS_VERSION: '1.0.1'

  AWS_SES_USERNAME: ''
  AWS_SES_PASSWORD: ''
  AWS_ACCESS_KEY_ID: ''
  AWS_SECRET_ACCESS_KEY: ''

  FOG_REGION: ''
  FOG_DIRECTORY: ''

  FACEBOOK_KEY: ''
  FACEBOOK_SECRET: ''

  GOOGLE_CLIENT_ID: ''
  GOOGLE_CLIENT_SECRET: ''

  ANDROID_GCM_KEY: ''

  IOS_PUSH_CERTIFICATE: ''
  IOS_PUSH_PASSPHRASE: ''
  IOS_PUSH_GATEWAY: ''

  MEMCACHE_HOST: '192.168.0.100'
  REDIS_IP_ADDRESS: 'localhost'
  REDIS_PORT: 6379

  FTP_HOST: 'assets.kandagacms.io'
  FTP_USER: ''
  FTP_FOLDER: ''
  FTP_PASSWORD: ''

development:
  <<: *default
  GOOGLE_SERVER_KEY: ''
  GOOGLE_APP_NAME: ''
  GOOGLE_APP_ID: ''
  GOOGLE_BROWSER_KEY: ''
  GMAIL_USERNAME: ''
  GMAIL_PASSWORD: ''

staging:
  <<: *default
  GOOGLE_SERVER_KEY: ''
  GOOGLE_APP_NAME: ''
  GOOGLE_APP_ID: ''
  GOOGLE_BROWSER_KEY: ''
  GMAIL_USERNAME: ''
  GMAIL_PASSWORD: ''

production:
  <<: *default
  GOOGLE_SERVER_KEY: ''
  GOOGLE_APP_NAME: ''
  GOOGLE_APP_ID: ''
  GOOGLE_BROWSER_KEY: ''
  GMAIL_USERNAME: ''
  GMAIL_PASSWORD: ''
```

#### MySQL [Optional]
4. Configure MySQL at `config/database.yml`
```yaml
#################################
#   MySQL                       #
#################################
default: &default
  adapter: mysql2
  encoding: unicode
  pool: 10
  host: 127.0.0.1
  port: 3306
  socket: /tmp/mysql.sock
  username: 
  password: 
  
development:
  <<: *default
  database: kandagacms

test:
  <<: *default
  database: kandagacms_test

staging:
  <<: *default
  database: kandagacms_staging

production:
  <<: *default
  database: kandagacms_pro
```

#### PostgreSQL [Optional]
4. Configure PostgreSQL at `config/database.yml`
```yaml
#################################
#   PostgreSQL                  #
#################################
default: &default
  adapter: postgresql
  encoding: unicode
  pool: 10
  host: 127.0.0.1
  port: 5432
  username:
  password:
  
development:
  <<: *default
  database: kandagacms_dev

test:
  <<: *default
  database: kandagacms_test

staging:
  <<: *default
  database: kandagacms_staging

production:
  <<: *default
  database: kandagacms_pro
```

#### SQLite [Optional]
4. Configure SQLite at `config/database.yml`
```yaml
#################################
#   SQLite                      #
#################################
default: &default
  adapter: sqlite3
  pool: 5
  timeout: 5000

development:
  <<: *default
  database: db/kandagacms.db

test:
  <<: *default
  database: db/kandagacms.db

staging:
  <<: *default
  database: db/kandagacms.db

production:
  <<: *default
  database: db/kandagacms_pro.db
```

#### MongoDB
5. Configure MongoDB at `config/mongoid.yml`
```yaml
#################################
#   MongoDB                     #
#################################
development:
  clients:
    default:
      database: kandagacms
      hosts:
        - 127.0.0.1:27017
      options:
  options:

staging:
  clients:
    default:
      database: kandagacms
      hosts:
        - 127.0.0.1:27017
      options:
  options:

production:
  clients:
    default:
      database: kandagacms_pro
      hosts:
        - 127.0.0.1:27017
      options:
  options:
```

### Secrets Key
6. Configure Secret at `config/secrets.yml`
```yaml
# Be sure to restart your server when you modify this file.

# Your secret key is used for verifying the integrity of signed cookies.
# If you change this key, all old signed cookies will become invalid!

# Make sure the secret is at least 30 characters and all random,
# no regular words or you'll be exposed to dictionary attacks.
# You can use `rake secret` to generate a secure secret key.

# Make sure the secrets in this file are kept private
# if you're sharing your code publicly.

development:
  secret_key_base: [secret_key]

test:
  secret_key_base: [secret_key]

staging:
  secret_key_base: [secret_key]

# Do not keep production secrets in the repository,
# instead read values from the environment.
production:
  secret_key_base: [secret_key]
  secret_token: [secret_token]
```

### Sidekiq
7. Configure Sidekiq at `config/sidekiq.yml`
```yaml
:concurrency: 5
:pidfile: tmp/pids/sidekiq.pid
:logfile: ./log/sidekiq.log

development:
  :concurrency: 10
test:
  :concurrency: 10
staging:
  :concurrency: 10
production:
  :concurrency: 20

:queues:
  - default
```

### Secret Token
8. Generate secret key for `config/secret.yml`
```ruby
bundle exec bin/rake secret
```

### Dependencies
9. Install dependency
```ruby
bundle install
```

### Web Server
10. Web Server Configuration (**USER CONFIGURATION** @ kandagacms)
* Puma 
```
int CONF_WEB_SERVER = 2;       // Default Running Webserver (1 = Unicorn, 2 = Puma / default)
```
* Unicorn 
```
int CONF_WEB_SERVER = 1;       // Default Running Webserver (1 = Unicorn, 2 = Puma / default)
```