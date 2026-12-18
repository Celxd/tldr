# migrate force

> Set the current database migration version without running a migration.
> More information: <https://github.com/golang-migrate/migrate/blob/master/cmd/migrate/README.md>.

- Set the migration version:

`migrate -source {{file://path/to/migrations}} -database {{driver://username:password@host:port/database}} force {{migration_version}}`
