DineFlow database and sample data

The db folder contains the application schema, queries and seed scripts. The drizzle folder contains SQL migrations and schema snapshots. Both folders mirror the files used by the application.

To initialize a local development database, follow the setup in code/README.txt and configure code/.env from code/.env.example. From the archive root, run the following commands after installing the dependencies in code.

cd code
npx drizzle-kit migrate
npm run db:seed

The seed script loads roles, users, inventory, menu items, floor plans and reservations.
