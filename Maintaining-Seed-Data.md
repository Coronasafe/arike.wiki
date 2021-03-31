We use [`seedbank`](https://github.com/james2m/seedbank) for maintaining our seed data. ✨

Our `db/seeds` workflow would be,
```
+ db
  + seeds
    + development
       user.seeds.rb          # Only seeded on development
       superuser.seeds.rb     # Only seeded on development
    + production
       settings.seeds.rb      # Only seeded on production
    seeds.rb                  # Common seeds
```

We can now also run seed commands in specific like,

`rails db:seed:development` to seed all `*.seeds.rb` in development folder.
[More Examples](https://github.com/james2m/seedbank#example)