## Folder Structure

After successfully deploy, your application would be look's like:

### Development / Staging
```
.
├── current -> /home/deploy/KandagaCMS.dev/release/201711031754_1509706492
├── afterinstall.sh
├── CHANGELOG
├── LICENSE
├── make-rb_deploy
├── preinstall.sh
├── puma_start.sh
├── puma_stop.sh
├── rb_deploy
├── rb_deploy.c
├── README.md
├── VERSION
├── release
│   ├── 201711031439_1509694746
│   ├── 201711031445_1509695138
│   └── 201711031754_1509706492
│       ├── config
│       │   ├── application.yml -> /home/deploy/KandagaCMS.dev/shared/config/database.yml
│       │   ├── database.yml -> /home/deploy/KandagaCMS.dev/shared/config/database.yml
│       │   ├── mongoid.yml -> /home/deploy/KandagaCMS.dev/shared/config/mongoid.yml
│       │   ├── pushr-staging.yml -> /home/deploy/KandagaCMS.dev/shared/config/pushr-staging.yml
│       │   ├── pushr-production.yml -> /home/deploy/KandagaCMS.dev/shared/config/pushr-production.yml
│       │   ├── secrets.yml -> /home/deploy/KandagaCMS.dev/shared/config/secrets.yml
│       │   ├── sidekiq.yml -> /home/deploy/KandagaCMS.dev/shared/config/sidekiq.yml
│       │   ├── puma 
│       │   │   ├── staging.rb -> /home/deploy/KandagaCMS.dev/shared/config/puma/staging.rb
│       │   │   └── production.rb -> /home/deploy/KandagaCMS.dev/shared/config/puma/production.rb
│       │   └── unicorn 
│       │       ├── staging.rb -> /home/deploy/KandagaCMS.dev/shared/config/unicorn/staging.rb
│       │       └── production.rb -> /home/deploy/KandagaCMS.dev/shared/config/unicorn/production.rb
│       ├── log -> /home/deploy/KandagaCMS.dev/shared/log
│       ├── public
│       │   ├── assets -> /home/deploy/KandagaCMS.dev/shared/public/assets
│       │   ├── system -> /home/deploy/KandagaCMS.dev/shared/public/system
│       │   └── uploads -> /home/deploy/KandagaCMS.dev/shared/public/uploads
│       ├── tmp 
│       │   ├── cache -> /home/deploy/KandagaCMS.dev/shared/tmp/cache
│       │   ├── pids -> /home/deploy/KandagaCMS.dev/shared/tmp/pids
│       │   └── sockets -> /home/deploy/KandagaCMS.dev/shared/tmp/sockets
│       ├── vendor
│       │   └── bundle -> /home/deploy/KandagaCMS.dev/shared/vendor/bundle
│       ├── faye.ru -> /home/deploy/KandagaCMS.dev/shared/faye.ru
│       └── .env -> /home/deploy/KandagaCMS.dev/shared/.env
└── shared
    ├── config
    │   ├── application.yml
    │   ├── database.yml
    │   ├── mongoid.yml
    │   ├── pushr-staging.yml
    │   ├── pushr-production.yml
    │   ├── secrets.yml
    │   ├── sidekiq.yml
    │   ├── puma
    │   │   ├── staging.rb
    │   │   └── production.rb
    │   └── unicorn
    │       ├── staging.rb
    │       └── production.rb
    ├── log
    ├── public
    │   ├── assets
    │   ├── system
    │   └── uploads
    ├── tmp
    │   ├── cache
    │   ├── pids
    │   └── sockets
    ├── vendor
    │   └── bundle
    ├── faye.ru
    └── .env
```

### Production
```
.
├── current -> /home/deploy/KandagaCMS/release/201711031754_1509706492
├── afterinstall.sh
├── CHANGELOG
├── LICENSE
├── make-rb_deploy
├── preinstall.sh
├── puma_start.sh
├── puma_stop.sh
├── rb_deploy
├── rb_deploy.c
├── README.md
├── VERSION
├── release
│   ├── 201711031439_1509694746
│   ├── 201711031445_1509695138
│   └── 201711031754_1509706492
│       ├── config
│       │   ├── application.yml -> /home/deploy/KandagaCMS/shared/config/database.yml
│       │   ├── database.yml -> /home/deploy/KandagaCMS/shared/config/database.yml
│       │   ├── mongoid.yml -> /home/deploy/KandagaCMS/shared/config/mongoid.yml
│       │   ├── pushr-staging.yml -> /home/deploy/KandagaCMS/shared/config/pushr-staging.yml
│       │   ├── pushr-production.yml -> /home/deploy/KandagaCMS/shared/config/pushr-production.yml
│       │   ├── secrets.yml -> /home/deploy/KandagaCMS/shared/config/secrets.yml
│       │   ├── sidekiq.yml -> /home/deploy/KandagaCMS/shared/config/sidekiq.yml
│       │   ├── puma 
│       │   │   ├── staging.rb -> /home/deploy/KandagaCMS/shared/config/puma/staging.rb
│       │   │   └── production.rb -> /home/deploy/KandagaCMS/shared/config/puma/production.rb
│       │   └── unicorn 
│       │       ├── staging.rb -> /home/deploy/KandagaCMS/shared/config/unicorn/staging.rb
│       │       └── production.rb -> /home/deploy/KandagaCMS/shared/config/unicorn/production.rb
│       ├── log -> /home/deploy/KandagaCMS/shared/log
│       ├── public
│       │   ├── assets -> /home/deploy/KandagaCMS/shared/public/assets
│       │   ├── system -> /home/deploy/KandagaCMS/shared/public/system
│       │   └── uploads -> /home/deploy/KandagaCMS/shared/public/uploads
│       ├── tmp 
│       │   ├── cache -> /home/deploy/KandagaCMS/shared/tmp/cache
│       │   ├── pids -> /home/deploy/KandagaCMS/shared/tmp/pids
│       │   └── sockets -> /home/deploy/KandagaCMS/shared/tmp/sockets
│       ├── vendor
│       │   └── bundle -> /home/deploy/KandagaCMS/shared/vendor/bundle
│       ├── faye.ru -> /home/deploy/KandagaCMS/shared/faye.ru
│       └── .env -> /home/deploy/KandagaCMS/shared/.env
└── shared
    ├── config
    │   ├── application.yml
    │   ├── database.yml
    │   ├── mongoid.yml
    │   ├── pushr-staging.yml
    │   ├── pushr-production.yml
    │   ├── secrets.yml
    │   ├── sidekiq.yml
    │   ├── puma
    │   │   ├── staging.rb
    │   │   └── production.rb
    │   └── unicorn
    │       ├── staging.rb
    │       └── production.rb
    ├── log
    ├── public
    │   ├── assets
    │   ├── system
    │   └── uploads
    ├── tmp
    │   ├── cache
    │   ├── pids
    │   └── sockets
    ├── vendor
    │   └── bundle
    ├── faye.ru
    └── .env
```