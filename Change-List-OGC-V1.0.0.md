## Change List
From the original [Melodies V0.2 Draft](https://covjson.org/spec/) to [OGC Candidate Community Standard](https://opengeospatial.github.io/ogcna-auto-review/21-069.html) for OGC Architecture Board review.

### Editorial only:
Added OGC front matter and structure: contents, abstract, scope, references, terminology, conventions, bibliography, revisions, etc

Kept original spec as a single chapter in OGC structure, rather than split into separate informative and normative sections 

Re-ordered Common Domain Types and JSON Objects sections

Moved Acknowledgement Section

[Clarified high level goals in preamble](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F22&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=r5R%2FFOWjUt4ECxLBr33eQm0pPiCOpKJ%2B5BFv0Wb0j7o%3D&reserved=0)

[Clarified the technical scope of the standard](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F24&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=wmKGkx57YxtHT14bAOoOfv1Z0vMJgAGPxW7P9cDfofw%3D&reserved=0)

[Clarified some common use case options](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F36&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=tYG4OgKhxAw0bvo4C1G9CPArHdRCeyfqdbORoF6Zxcc%3D&reserved=0)

[Clarified conceptual, logical and physical encoding distinctions](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F40&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=0yzCd0E6t6WbrUd%2F478cW39I4w22UX5vlMLzL4j0V00%3D&reserved=0)

[Clarified CoverageJSON relationship to ISO19143:2005 and OGC09-146r8](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F47&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=LZl5glOELQ5M1BTLBTwVFEj3VwFpSp2IwjPZK35MOIc%3D&reserved=0)

[Alignment with the OGC Standards Baseline described](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F33&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=wInKU8suCAjolnfBFWY8g34I%2F%2BcdbhqidK26uX7RDA0%3D&reserved=0)

[Clarified use temporal ISO terminology](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F60&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=JGO4gseYoKywmXJ0xnC8%2FdwaXu1TO9ahH40SgvbHfgs%3D&reserved=0)

[Clarified use of PROJJSON and WKT2 for CRS ](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F26&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=5qvSeRmzr%2BjNXS416LTNjm0byEiNSSZ5N8bjE29h6KY%3D&reserved=0)
 
### Restriction/De-scoping:
[Removal of bespoke in-line CRS option](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F59&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=HjRSZP1Ud0MSmWjKYmAJ6%2FcifkwsiiaSYQPCsqDYrqU%3D&reserved=0)

[The 22 outstanding CoverageJSON issues](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F11&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=aBQ324NTZsVAgmRd4jdhYwBDFHmq0otiSEVQJRHLx4A%3D&reserved=0) were addressed, closed or moved into the possible future developments plan 

[Option for rangeAlternates removed](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F35&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=3o4J1l%2B6nXZp53K5%2FuVe9o83fpExYq09KVMKTHg3j1Q%3D&reserved=0)

[Clarified and restricted the dimensionality of Domains and nDarrays](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fopengeospatial%2FCoverageJSON%2Fissues%2F68&data=05%7C01%7Cchris.little%40metoffice.gov.uk%7C39fffe826b10476ca90f08da4eab377f%7C17f1816120d7474687fd50fe3e3b6619%7C0%7C0%7C637908794523501000%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=Q8XgnIcD4UfIo%2FEK9L26s3jeuikMNKs5RgmSKSwtLJs%3D&reserved=0)
 
### Additions:
Intellectual Property Rights status clarified

Added complete JSON Schema. Also added the JSON Schema to the community Sandbox/Playground