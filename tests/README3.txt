DineFlow integration tests

This folder contains copies of the integration tests in code/tests. From the archive root, run the following commands after installing dependencies in code.

cd code

For the React and store integration tests, run this Jest command.

npm test -- --runInBand --runTestsByPath tests/analyticsIntegration.test.tsx tests/authAndFloorIntegration.test.tsx tests/billingIntegration.test.tsx tests/homeKitchenIntegration.test.tsx tests/kitchenIntegration.test.tsx tests/orderAndFloorIntegration.test.tsx tests/schedulingIntegration.test.tsx

For the database and HTTP tests, configure code/.env with a local PostgreSQL DATABASE_URL. The PostgreSQL user needs permission to create databases. The runner creates and removes a temporary database for each suite. Run the following command from code.

npm run test:features
