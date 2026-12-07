DineFlow unit tests

This folder contains copies of the unit tests in code/tests. From the archive root, run the following commands after installing the dependencies in code.

cd code
npm test -- --runInBand --runTestsByPath tests/analyticsReport.test.ts tests/analyticsRoutes.test.ts tests/authStore.test.ts tests/billingRoutes.test.ts tests/floorStore.test.ts tests/inventoryApiRoute.test.ts tests/inventoryStore.test.tsx tests/orderCancellationRoutes.test.ts tests/orderStatusRoute.test.ts tests/orderStore.test.ts tests/proxy.test.ts tests/reservationStore.test.ts tests/saveImage.test.ts tests/schedulingAccess.test.ts tests/schedulingRoutes.test.ts tests/useNotifications.test.ts
