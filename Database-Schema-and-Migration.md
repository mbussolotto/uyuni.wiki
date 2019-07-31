# Introduction to the Uyuni DB schema

**🤗 This page needs love!**


## Contribution

Modifications in the Uyuni database involves two distinct tasks:

 1. Editing the schema definition
 2. Adding a migration script from the previous state

Following sections provide guidelines for each of these tasks.

## 1. Schema definition

The spacewalk schema is located under spacewalk/schema/spacewalk in the source tree.

There are 3 directories:

* common
* postgres
* oracle

All definitions that work on both databases are under common/. Those that can't be made in a compatible way (eg. complex stored procedures), go into postgres/ or oracle/. Triggers are DB specific.

The table definitions that are under common, have to be in oracle format (eg. datatypes), as there is an automatic script that generates the postgres version out of it.

Under each directory you will find 3 subdirectories:

* tables : table definitions
* views : views definitions
* data : initial data

You can alter the order that the tables are created by editing tables.deps in that directory.

## 2. Schema upgrade

Under spacewalk/schema/spacewalk/upgrade you will find upgrade paths for different versions.
This path includes all the migration scripts which are executed in order to alter the schema into desired state for existing databases.
Migration scripts can be seen as DML diffs for any schema change.
For every change made in the schema, proper migration scripts must be added to the upgrade path under the correct (next) version (e.g. `susemanager-schema-4.0.12-to-susemanager-schema-4.0.13`).

Oracle/Postgres conversion works in a similar way as schema definitions.
The conversion from Oracle to Postgres is not run in **1.7**, so you will have to duplicate them for both databases.
For **2.1** and later the conversion is done. You only need the duplication if the syntax is too different like for trigger or some _alter table_ statements.

The scripts here are numbered and can contain a suffix .oracle or .postgres if they are specific to one database (eg. 001-add-rhnFooTable.sql.oracle).

The postgres version has to contain a line like:

    -- oracle equivalent source sha1 b14267384bc104605623a41b755e68e0103b5aa8

Which is used by the build system to detect schemas where one was updated but not the other.

# SUSE Manager schema maintenance process

For SUSE Manager we 'branched' the database schema. This means we need to take care about upstream changes
and copy the migration scripts into our migration directory.

This would work best directly after a merge from upstream.

## Process how to merge database schema migrations

After we created a branch for the next release, the master is open for merges from upstream again. 
First we create a migration directory which later needs to be renamed with the correct versions.

<pre>
   $> cd schema/spacewalk/upgrade/
   $> mkdir susemanager-schema-next
</pre>

For development of Uyuni 4.0.13 we have the **susemanager-schema-4.0.12-to-susemanager-schema-4.0.13**
directory.

After every merge we need to do the following:

* look for new upstream migrations in spacewalk-schema-&lt;oldversion&gt;-to-spacewalk-schema-&lt;nextversion&gt;
* if the migration comes from SUSE Manager, because we 'upstreamed' a feature nothing is todo, otherwise:
* copy new scripts to susemanager-schema-next
* change the prefix number to keep the correct order
* check, if we did changes on this table,package,procedure,function,whatever which need to be keept. If yes:
* merge our changes into the update script

## List of Uyuni specific changes

Here is a list of Uyuni specific changes we need to care about while copying schema migration
scripts. Patches are available in git at _schema/sm-specific-schema-patches/_

1. available_family_subscriptions feature introduced changes in **rhn_channel package**. This affects the body and header (.pkb and .pks files).
    * rhn_channel-pks.oracle.dif
    * rhn_channel-pkb.oracle.dif
    * rhn_channel-pkb.postgresql.dif

2. bare metal - introduce the bootstrap entitelement. This affects:
    * rhn_entitlements.pkb
    * rhn_server.pkb
    * create_first_org
    * create_new_org

3. speedup inter DB link (postgres only)
    * pg_dblink_exec

## helper script scopy.sh

I wrote a helper script to copy the schema migration automatically from upstream to SUMA. This script
is named **scopy.sh** and is part of the git repo in git at _schema/sm-specific-schema-patches/_ .

### How to use scopy.sh

Go to the update directory:

> cd schema/spacewalk/update

Call scopy.sh from here:

> ../../sm-specific-schema-patches/scopy.sh

Check the output. It copies new scripts, and if a script changed it prints a warning with 
a `diff` command. Check it and if needed, copy the upstream changes manually.

Call scopy.sh a second time:

> ../../sm-specific-schema-patches/scopy.sh

For the files above scopy.sh do not copy the upstream migration, but the merged file for the initial
setup. This produce a _NEED CHECK_ on the second run. If you have verified, that this is ok, you can
create a template to prefent this message.

Store the diff as _schema/sm-specific-schema-patches/template/&lt;schema-mig-file&gt;.dif_ .
If the real diff is equal to the stored one, scopy.sh will not print this warning.
