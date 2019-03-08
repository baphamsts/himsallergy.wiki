Welcome to the himsallergy wiki!

THIS is the Test of HiMS in healthcare Domain.
Build a Page to manage view Patient Allergy History.

The solution architect build with the main idea of DDD, with separated of concerns and some contracts and converters between different domains and terminologies.
For example in some clinic they call Patient is Client with ClientID, ClientName, but in Hospiatal they call them Patient with PatientId, PatientName.

There are 2 main projects

- AllergyHistory (the web mvc page)
- AllergyHistopry.API (the API)

The AllergyHistopry.DAL in this solution was tested and can work with a sqlserver and database, but in this Test scope this project just used it to return some fake data to test the dataflow.

All of them is written in C# .NET core 2.2 and .NET standards 2.0 library so make sure you have appropriate environment to run.