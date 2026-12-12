# When every test builds the same database

Time a fresh database, migrations, seed data and cleanup separately.
Keep the number of workers fixed. If the migrations run once per job
already, copying a database per test can add work.

At [TripEagle](https://bksoftwaredevelopment.com/blog/fast-database-tests-migrate-a-template-once),
the three CI shards took 626, 610 and 840 seconds of test time. With
one migrated template and a copy per test they took 340, 338 and 284.
The longest test time fell from 840 to 340 seconds and moved from
shard three to shard one. Use job finish times to measure PR wait.

## Try it on a disposable PostgreSQL instance

Use this only where the suite already owns an isolated test instance
and has the privileges it needs. Keep the existing path for tests of
installation, migration, upgrade, rollback or the initial state itself.

1. Build a private template from this checkout's migrations once per
   job for each distinct starting schema. Use the same owner and seed
   only data that should be identical. Keep fresh IDs, timestamps and
   test-specific data in the per-test setup. If the template fails to
   build, fail the run.
2. Close every connection to the template, including idle pools.
   From another database, outside a transaction, use
   `CREATE DATABASE test_copy TEMPLATE test_template`. Give the template
   and each copy unique names across concurrent jobs and tests. If
   tests used to get separate databases, each still gets its own.
3. Match the original roles, ownership, database settings and grants.
   PostgreSQL leaves database-level settings and permissions behind.
   Compare a copy with a freshly migrated database as the application
   role. Check an operation it can perform and, where applicable, a
   write it must refuse. If they differ, keep the original setup.
4. Close each copy's pools and remove it on success or failure. Dispose
   of the job's instance on cancellation. Check peak disk use and the
   time to clean up with the normal worker count.

Prove isolation. Commit a row in one test, then check that another
copy cannot see it. Run the pair in both orders and concurrently.
Keep the full suite, compare reports by name and run the break-it
probe in `measuring.md`. Measure the entire job including the template
build. A copy that saves time on a small seed may lose it on a large one.
