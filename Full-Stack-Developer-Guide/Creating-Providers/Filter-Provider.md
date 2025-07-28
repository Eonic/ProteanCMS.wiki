
| FilterType | Project Specific To|Schema Name | Stored Procedure Name | Index Name |  Path|  
|--|--|--|--|--|--|
|Page  |Protean  | Product	 |spGetPagesByParentPageId  |  |  |
| Price |  Protean|  SKU|  spGetPriceRange	  | Price |(Content/Prices/Price[@type="sale"])[1]|
| PriceBand |  Protean|  SKU|  spGetPriceRange	  | Price |(Content/Prices/Price[@type="sale"])[1]|
| GroupSize  |IntotheBlue  | Product	 | spGetGroupSizeRange |  GroupSize|  (Content/Restrictions/@maxGroupSize)[1]|
| Offer |Protean  | Product	 | spGetOffersForFilter	 |  |  |
| Occasion|IntotheBlue	| Product	 | spGetAllOccasions|  |  |
| Age|IntotheBlue	| Product	 | spGetAgeRange|Min Age  | (Content/Restrictions/@minAge)[1]|			
| || | | Max Age |(Content/Restrictions/@maxAge)[1]  |
| Location|IntotheBlue	| Product	 | |  |  |
| Weight|IntotheBlue	| Product	 | spGetAllOccasions| weight |  (Content/Restrictions/@minWeight)[1]|
| Rating|IntotheBlue	| Product	 |  rating|  (Content/@ratingAvg)[1][1]|



---

- [Back to Creating Providers](/Full-Stack-Developer-Guide/Creating-Providers)

---




 