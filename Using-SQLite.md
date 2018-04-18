The credentials live at `~/.config/gcloud/credentials.db` as a SQLite 3 database.

There is only one table, `credentials`, which looks like this:

```sql
CREATE TABLE "credentials" (account_id TEXT PRIMARY KEY, value BLOB);
```

I can find all the accounts enabled via:

```sql
select account_id from credentials;
```

This returns `naftuli.kay@mydomain.com` for me.

Next, we can extract the actual underlying blob:

```sql
select value from credentials where account_id == "naftuli.kay@mydomain.com";
```

Now we've got the JSON blob which we can now parse and export into an environment variable.