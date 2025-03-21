# How to use Attribute Pricing

## First a few disclaimers

1. This module is not intelligent in that if you have two small parcel items it will not calculate that they need to be medium parcel. What it does is it simply looks for the largest shipping requirement in the list of items being shipped and uses this as the minimum method of shipping.
2. If the pricing criteria determine that the shipping method needs to be higher than the method selected then that method will be used unless you have set exact attributes in all modules then you run the risk of no shipping modules being available.
   - **If you wish to exclude an item from being shipped by any Big Royal Mail method select the "Do Not Use Any Big Royal Mail Modules."** 
   - The tables below show what methods will be available for different attribute settings.

## If Attribute match is set to false (the default value)

| Module                    | None | Large Letter | Small Parcel | Medium Parcel | Special Delivery & Parcel Force |
|---------------------------|------|--------------|--------------|---------------|---------------------------------|
| rm1stlargeletter.php      | Y    | Y            | N            | N             | N                               |
| rm1stlargelettersf.php    | Y    | Y            | N            | N             | N                               |
| rm1stletter.php           | Y    | N            | N            | N             | N                               ▋