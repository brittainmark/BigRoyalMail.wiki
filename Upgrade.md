# Big Royal Mail

If you have found this useful and would like to reward the maintainer you can make a donation through PayPal by sending your donation to messages@inner-light.co.uk or follow this link [to Donate](https://www.innerlightworkers.co.uk/donate.htm).

## How to upgrade to the latest Version of Big Royal Mail

**IMPORTANT:** Version 3.7.0 onwards has been designed to work with Zen Cart V1.5.8 upwards. If you are using a version of Zen Cart before this, it will not function correctly. However, you can still use the mmmYYYYUpdate.sql files to update your rates.

### Choose your current version

- [3.8 any](#from-version-37-to-38-any)
- [3.7 any](#from-version-37-to-38-any)
- [3.6 any](#from-version-350-to-36-any)
- [3.5 any](#from-version-350-to-36-any)
- [3.4.1](#from-version-321-to-34-any)
- [3.4.0](#from-version-321-to-34-any)
- [3.3.9](#from-version-321-to-34-any)
- [3.3.8](#from-version-321-to-34-any)
- [3.3.7](#from-version-321-to-34-any)
- [3.3.6](#from-version-321-to-34-any)
- [3.3.5](#from-version-321-to-34-any)
- [3.3.4](#from-version-321-to-34-any)
- [3.3.3](#from-version-321-to-34-any)
- [3.3.2](#from-version-321-to-34-any)
- [3.3.1](#from-version-321-to-34-any)
- [3.3.0](#3from-version-321-to-34-any)
- [3.2.3](#from-version-321-to-34-any)
- [3.2.2](#from-version-321-to-34-any)
- [3.2.1](#from-version-321-to-34-any)
- [3.2.0](#from-version-32)
- [3.1 any](#from-version-31)
- [3.0.1](#from-version-301)
- [3.0.0 or 3.0.0a](#3.0)
- [2. any](#2.0)

**NB.** If you are using Zen Cart Version 1.3.8 and you are required to run Install3.2.sql, you will need to use the script in 1.3.8_scripts and not the one in the top level.

### From Version 3.7 to 3.8 any

1. If you are using Zen Cart 1.5.7 or below, BigRoyalMail may still work if you do not remove the current language files.
2. If you are using Zen Cart 1.5.8 or above and have not deleted the old language files, see [From Version 3.5.0 to 3.6 any](#3.5.0) below.

   1. Copy the files from BigRoyalMail_V3.9.0/includes/* and BigRoyalMail_V3.9.0/images/* onto your server into:  
      YOUR_SHOPPING_CART_DIRECTORY/includes/  
      YOUR_SHOPPING_CART_DIRECTORY/images/

3. To apply the latest rates either:

   1. Run apr2024Update.sql:

      1. **Backup your database before running the update.**
      2. Login to your Zen Cart admin.
      3. Use Tools -> Install SQL Patches.
      4. Copy the contents of apr2024Update.sql and paste it into the text window or use the Browse button to load apr2024Update.sql into Zen Cart.
      5. Press the send button to execute the script.

   2. OR Uninstall and reinstall all the Royal Mail shipping modules you are using.  
      **Note:** This will remove all handling fees and override changes to country codes you may have made. So please note any changes you have made before you begin.

      1. Login to your Zen Cart admin.
      2. Use Admin -> Modules -> Shipping.
      3. For each of the modules installed:
         - Green dot in sort order: installed and in use.
         - Yellow dot in sort order: Installed not in use.
      4. Highlight by clicking the module line.
      5. Click Remove Module.
      6. Click Remove Module on the confirmation message.
      7. Click Install Module.  
         **NB.** If the dot after status was Yellow, you do not need to reinstall as you were not using it so skip remaining steps for that module.
      8. Modify Enable this shipping option to True to turn the module on.
      9. If you do not want to display invalid shipping options, modify Hide Invalid Shipping to True.
      10. Check the handling fee/s and modify if necessary.
      11. Click Update.

4. If you use printed paper rates, after you have installed all the modules you need, run PrintedPapers.sql:

   1. **Backup your database before running the update.**
   2. Login to your Zen Cart admin.
   3. Use Tools -> Install SQL Patches.
   4. Copy the contents of PrintedPapers.sql and paste it into the text window or use the Browse button to load PrintedPapers.sql into Zen Cart.
   5. Press the send button to execute the script.

### From Version 3.5.0 to 3.6 any

1. If you are using Zen Cart 1.5.7 or below, BigRoyalMail may still work if you do not remove the current language files.
2. If you are using Zen Cart 1.5.8 or above, delete all the BigRoyalMail language files from YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping:
   - rm1stlargeletter.php
   - rm1stlargelettersf.php
   - rm1stletter.php
   - rm1stlettersf.php
   - rm1stmedparcel.php
   - rm1stmedparcelsf.php
   - rm1stsmlparcel.php
   - rm1stsmlparcelsf.php
   - rm2ndlargeletter.php
   - rm2ndlargelettersf.php
   - rm2ndletter.php
   - rm2ndlettersf.php
   - rm2ndmedparcel.php
   - rm2ndmedparcelsf.php
   - rm2ndsmlparcel.php
   - rm2ndsmlparcelsf.php
   - rmamlargeletter.php
   - rmamlargelettersf.php
   - rmamletter.php
   - rmamlettersf.php
   - rmamparcel.php
   - rmamparcelsf.php
   - rmamtlargeletter.php
   - rmamtletter.php
   - rmamtparcel.php
   - rmamtslargeletter.php
   - rmamtsletter.php
   - rmamtsparcel.php
   - rmpfexpress10.php
   - rmpfexpress24.php
   - rmpfexpress48.php
   - rmpfexpress9.php
   - rmpfexpressam.php
   - rmpfgeconomy.php
   - rmpfgexpress.php
   - rmpfgpriority.php
   - rmpfgvalue.php
   - rmpfiexpress.php
   - rmsmparcel.php
   - rmspecialdelivery.php
   - rmspecialdelivery9am.php
   - rmspecialdeliverysat.php
   - rmspecialdeliverysat9am.php

3. If you have modified any of the language files and saved them to your template, these will need changing to 'lang.' files and modifying to the Zen Cart 1.5.8 standard. See [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/).
4. Copy the files from BigRoyalMail_V3.9.0/includes/* and BigRoyalMail_V3.9.0/images/* onto your server into:  
   YOUR_SHOPPING_CART_DIRECTORY/includes/  
   YOUR_SHOPPING_CART_DIRECTORY/images/
5. Uninstall and reinstall all the Royal Mail shipping modules you are using.  
   **Note:** This will remove all handling fees and override changes to country codes you may have made. So please note any changes you have made before you begin.

   1. Login to your Zen Cart admin.
   2. Use Admin -> Modules -> Shipping.
   3. For each of the modules installed:
      - Green dot in sort order: installed and in use.
      - Yellow dot in sort order: Installed not in use.
   4. Highlight by clicking the module line.
   5. Click Remove Module.
   6. Click Remove Module on the confirmation message.
   7. Click Install Module.  
      **NB.** If the dot after status was Yellow, you do not need to reinstall as you were not using it so skip remaining steps for that module.
   8. Modify Enable this shipping option to True to turn the module on.
   9. If you do not want to display invalid shipping options, modify Hide Invalid Shipping to True.
   10. Check the handling fee/s and modify if necessary.
   11. Click Update.

6. If you use printed paper rates, after you have installed all the modules you need, run PrintedPapers.sql:

   1. **Backup your database before running the update.**
   2. Login to your Zen Cart admin.
   3. Use Tools -> Install SQL Patches.
   4. Copy the contents of PrintedPapers.sql and paste it into the text window or use the Browse button to load PrintedPapers.sql into Zen Cart.
   5. Press the send button to execute the script.

### From Version 3.2.1 to 3.4 any

1. If you are using Zen Cart 1.5.7 or below, BigRoyalMail may still work if you do not remove the current language files.
2. If you are using Zen Cart 1.5.8 or above, delete all the BigRoyalMail language files from YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping:
   - rm1stlargeletter.php
   - rm1stlargelettersf.php
   - rm1stletter.php
   - rm1stlettersf.php
   - rm1stmedparcel.php
   - rm1stmedparcelsf.php
   - rm1stsmlparcel.php
   - rm1stsmlparcelsf.php
   - rm2ndlargeletter.php
   - rm2ndlargelettersf.php
   - rm2ndletter.php
   - rm2ndlettersf.php
   - rm2ndmedparcel.php
   - rm2ndmedparcelsf.php
   - rm2ndsmlparcel.php
   - rm2ndsmlparcelsf.php
   - rmamlargeletter.php
   - rmamlargelettersf.php
   - rmamletter.php
   - rmamlettersf.php
   - rmamparcel.php
   - rmamparcelsf.php
   - rmamtlargeletter.php
   - rmamtletter.php
   - rmamtparcel.php
   - rmamtslargeletter.php
   - rmamtsletter.php
   - rmamtsparcel.php
   - rmpfexpress10.php
   - rmpfexpress24.php
   - rmpfexpress48.php
   - rmpfexpress9.php
   - rmpfexpressam.php
   - rmpfgeconomy.php
   - rmpfgexpress.php
   - rmpfgpriority.php
   - rmpfgvalue.php
   - rmpfiexpress.php
   - rmsmparcel.php
   - rmspecialdelivery.php
   - rmspecialdelivery9am.php
   - rmspecialdeliverysat.php
   - rmspecialdeliverysat9am.php

3. If you have modified any of the language files and saved them to your template, these will need changing to 'lang.' files and modifying to the Zen Cart 1.5.8 standard. See [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/).
4. Remove EU modules:
   1. Delete the following files:
      - rmamteuletter.php
      - rmamteulargeletter.php
      - rmamteuparcel.php

      From:
      - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping
      - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping

5. Remove all the configuration values.  
   **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

   1. Make a note of all the Royal Mail shipping modules you are using:

      1. Login to your Zen Cart admin.
      2. Use Admin -> Modules -> Shipping.
      3. For each of the modules installed:
         - Green dot in sort order: installed and in use.
         - Yellow dot in sort order: Installed not in use.

   2. Run RemoveAll.sql to remove the values from the configuration tables.  
      **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

      1. **Backup your database before running the update.**
      2. Login to your Zen Cart admin.
      3. Use Tools -> Install SQL Patches.
      4. Copy the contents of RemoveAll.sql and paste it into the text window or use the Browse button to load RemoveAll.sql into Zen Cart.
      5. Press the send button to execute the script.

6. Copy the files from BigRoyalMail_V3.9.0/includes/* and BigRoyalMail_V3.9.0/images/* onto your server into:  
   YOUR_SHOPPING_CART_DIRECTORY/includes/  
   YOUR_SHOPPING_CART_DIRECTORY/images/
7. Reinstall all the Royal Mail shipping modules you require:

   1. Login to your Zen Cart admin.
   2. Use Admin -> Modules -> Shipping.
   3. Highlight by clicking the module line.
   4. Click Install Module.
   5. Modify Enable this shipping option to True to turn the module on.
   6. If you do not want to display invalid shipping options, modify Hide Invalid Shipping to True.
   7. Check the country codes and handling fee(s) and modify if necessary.
   8. Click Update.

8. If you use printed paper rates, after you have installed all the modules you need, run PrintedPapers.sql:

   1. Login to your Zen Cart admin.
   2. Use Tools -> Install SQL Patches.
   3. Copy the contents of PrintedPapers.sql and paste it into the text window or use the Browse button to load PrintedPapers.sql into Zen Cart.
   4. Press the send button to execute the script.

### From Version 3.2.0

1. If you are using Zen Cart 1.5.7 or below, BigRoyalMail may still work if you do not remove the current language files.
2. If you are using Zen Cart 1.5.8 or above, delete all the BigRoyalMail language files from YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping:

    - rm1stlargeletter.php
    - rm1stlargelettersf.php
    - rm1stletter.php
    - rm1stlettersf.php
    - rm1stmedparcel.php
    - rm1stmedparcelsf.php
    - rm1stsmlparcel.php
    - rm1stsmlparcelsf.php
    - rm2ndlargeletter.php
    - rm2ndlargelettersf.php
    - rm2ndletter.php
    - rm2ndlettersf.php
    - rm2ndmedparcel.php
    - rm2ndmedparcelsf.php
    - rm2ndsmlparcel.php
    - rm2ndsmlparcelsf.php
    - rmamlargeletter.php
    - rmamlargelettersf.php
    - rmamletter.php
    - rmamlettersf.php
    - rmamparcel.php
    - rmamparcelsf.php
    - rmamtlargeletter.php
    - rmamtletter.php
    - rmamtparcel.php
    - rmamtslargeletter.php
    - rmamtsletter.php
    - rmamtsparcel.php
    - rmpfexpress10.php
    - rmpfexpress24.php
    - rmpfexpress48.php
    - rmpfexpress9.php
    - rmpfexpressam.php
    - rmpfgeconomy.php
    - rmpfgexpress.php
    - rmpfgpriority.php
    - rmpfgvalue.php
    - rmpfiexpress.php
    - rmsmparcel.php
    - rmspecialdelivery.php
    - rmspecialdelivery9am.php
    - rmspecialdeliverysat.php
    - rmspecialdeliverysat9am.php

3. If you have modified any of the language files and saved them to your template, these will need changing to 'lang.' files and modifying to the Zen Cart 1.5.8 standard. See [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/).
4. Remove the following files:

    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmsmparcelsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmsmparcelsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamasparcel.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamasparcel.php

5. Remove all the configuration values.

    **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

    If you have made any changes to country codes or added any handling fees they will be removed so please make a note of them so you can reinput them when you have reinstalled the modules you require.

    1. Make a note of all the Royal Mail shipping modules you are using:

        - Login to your Zen Cart admin.
        - Use Admin -> Modules -> Shipping.
        - For each of the modules installed:
            - Green dot in sort order: installed and in use.
            - Yellow dot in sort order: Installed not in use.

    2. Run RemoveAll.sql to remove the values from the configuration tables.

        **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

        If you have made any changes to country codes or added any handling fees they will be removed so please make a note of them so you can reinput them when you have reinstalled the modules you require.

        - **Backup your database before running the update.**
        - Login to your Zen Cart admin.
        - Use Tools -> Install SQL Patches.
        - Copy the contents of RemoveAll.sql and paste it into the text window or use the Browse button to load RemoveAll.sql into Zen Cart.
        - Press the send button to execute the script.

6. Copy the files from BigRoyalMail_V3.9.0/includes/* and BigRoyalMail_V3.9.0/images/* onto your server into:

    - YOUR_SHOPPING_CART_DIRECTORY/includes/
    - YOUR_SHOPPING_CART_DIRECTORY/images/

7. Reinstall all the Royal Mail shipping modules you require:

    - Login to your Zen Cart admin.
    - Use Admin -> Modules -> Shipping.
    - Highlight by clicking the module line.
    - Click Install Module.
    - Modify Enable this shipping option to True to turn the module on.
    - If you do not want to display invalid shipping options, modify Hide Invalid Shipping to True.
    - Check the country codes and handling fee(s) and modify if necessary.
    - Click Update.

8. If you use printed paper rates, run PrintedPapers.sql:

    - Login to your Zen Cart admin.
    - Use Tools -> Install SQL Patches.
    - Copy the contents of PrintedPapers.sql and paste it into the text window or use the Browse button to load PrintedPapers.sql into Zen Cart.
    - Press the send button to execute the script.

### From Version 3.1.?

1. If you are using Zen Cart 1.5.7 or below, BigRoyalMail may still work if you do not remove the current language files.
2. If you are using Zen Cart 1.5.8 or above, delete all the BigRoyalMail language files from YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping:

    - rm1stlargeletter.php
    - rm1stlargelettersf.php
    - rm1stletter.php
    - rm1stlettersf.php
    - rm1stmedparcel.php
    - rm1stmedparcelsf.php
    - rm1stsmlparcel.php
    - rm1stsmlparcelsf.php
    - rm2ndlargeletter.php
    - rm2ndlargelettersf.php
    - rm2ndletter.php
    - rm2ndlettersf.php
    - rm2ndmedparcel.php
    - rm2ndmedparcelsf.php
    - rm2ndsmlparcel.php
    - rm2ndsmlparcelsf.php
    - rmamlargeletter.php
    - rmamlargelettersf.php
    - rmamletter.php
    - rmamlettersf.php
    - rmamparcel.php
    - rmamparcelsf.php
    - rmamtlargeletter.php
    - rmamtletter.php
    - rmamtparcel.php
    - rmamtslargeletter.php
    - rmamtsletter.php
    - rmamtsparcel.php
    - rmpfexpress10.php
    - rmpfexpress24.php
    - rmpfexpress48.php
    - rmpfexpress9.php
    - rmpfexpressam.php
    - rmpfgeconomy.php
    - rmpfgexpress.php
    - rmpfgpriority.php
    - rmpfgvalue.php
    - rmpfiexpress.php
    - rmsmparcel.php
    - rmspecialdelivery.php
    - rmspecialdelivery9am.php
    - rmspecialdeliverysat.php
    - rmspecialdeliverysat9am.php

3. If you have modified any of the language files and saved them to your template, these will need changing to 'lang.' files and modifying to the Zen Cart 1.5.8 standard. See [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/).
4. Remove the following files:

    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery1000.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery2500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am1000.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am2500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamassmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamassmallpacket500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamsmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmsmsmallpacket.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmspecialdelivery1000.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmspecialdelivery2500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am1000.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am2500.php
    - YOUR_SHOPPING_CART_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php

5. Remove all the configuration values.

    **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

    If you have made any changes to country codes or added any handling fees they will be removed so please make a note of them so you can reinput them when you have reinstalled the modules you require.

    1. Make a note of all the Royal Mail shipping modules you are using:

        - Login to your Zen Cart admin.
        - Use Admin -> Modules -> Shipping.
        - For each of the modules installed:
            - Green dot in sort order: installed and in use.
            - Yellow dot in sort order: Installed not in use.

    2. Run RemoveAll.sql to remove the values from the configuration tables.

        **Note:** This will remove the configuration values from all the Big Royal Mail methods and set them to uninstalled.

        If you have made any changes to country codes or added any handling fees they will be removed so please make a note of them so you can reinput them when you have reinstalled the modules you require.

        - **Backup your database before running the update.**
        - Login to your Zen Cart admin.
        - Use Tools -> Install SQL Patches.
        - Copy the contents of RemoveAll.sql and paste it into the text window or use the Browse button to load RemoveAll.sql into Zen Cart.
        - Press the send button to execute the script.

6. Copy the files from BigRoyalMail_V3.9.0/includes/* and BigRoyalMail_V3.9.0/images/* onto your server into:

    - YOUR_SHOPPING_CART_DIRECTORY/includes/
    - YOUR_SHOPPING_CART_DIRECTORY/images/

7. Reinstall all the Royal Mail shipping modules you require:

    - Login to your Zen Cart admin.
    - Use Admin -> Modules -> Shipping.
    - Highlight by clicking the module line.
    - Click Install Module.
    - Modify Enable this shipping option to True to turn the module on.
    - If you do not want to display invalid shipping options, modify Hide Invalid Shipping to True.
    - Check the country codes and handling fee(s) and modify if necessary.
    - Click Update.

8. If you use printed paper rates, run PrintedPapers.sql:

    - Login to your Zen Cart admin.
    - Use Tools -> Install SQL Patches.
    - Copy the contents of PrintedPapers.sql and paste it into the text window or use the Browse button to load PrintedPapers.sql into Zen Cart.
    - Press the send button to execute the script.

9. Run Install3.2.sql to add the Attributes:

    - Login to your Zen Cart admin.
    - Use Tools -> Install SQL Patches.
    - Copy the contents of Install3.2.sql and paste it into the text window or use the Browse button to load Install3.2.sql into Zen Cart.
    - Press the send button to execute the script.

    **NB.** If you are running Zen Cart 1.5.7 this will generate 2 'Query incomplete: missing closing semicolon.' error messages before the final 'Success: 36 statement(s) processed.' message. These errors are because multiline SQL statements are being incorrectly flagged as errors. This has been fixed in 1.5.7a and above.

HTML to Markdown Converter

Supported: HTML, HTM files

Drag and drop your HTML file here

OR

# Big royal Mail

If you have found this useful and would like to reward the
maintainer you can make a donation through paypal sending your
donation to messages@inner-light.co.uk or follow this link
[to
Donate](https://www.innerlightworkers.co.uk/donate.htm)

# How to upgrade to the latest Version of Big Royal Mail

**IMPORTANT:** Version 3.7.0 onwards has been designed
to work with Zen Cart V1.5.8 upwards If you are using a version of
zen cart before this it will not function correctly.
However
you can still use the mmmYYYYUpdate.sql files to update your rates.

Choose your current version

* [3.8 any](#3.7.0)
* [3.7 any](#3.7.0)
* [3.6 any](#3.5.0)
* [3.5 any](#3.5.0)
* [3.4.1](#3.2.1)
* [3.4.0](#3.2.1)
* [3.3.9](#3.2.1)
* [3.3.8](#3.2.1)
* [3.3.7](#3.2.1)
* [3.3.6](#3.2.1)
* [3.3.5](#3.2.1)
* [3.3.4](#3.2.1)
* [3.3.3](#3.2.1)
* [3.3.2](#3.3.1)
* [3.3.1](#3.2.1)
* [3.3.0](#3.2.1)
* [3.2.3](#3.2.1)
* [3.2.2](#3.2.1)
* [3.2.1](#3.2.1)
* [3.2.0](#3.2)
* [3.1. any](#3.1)
* [3.0.1](#3.0.1)
* [3.0.0 or 3.0.0a](#3.0)
* [2. any](#2.0)
* **NB. If you are using Zen cart Version
  1.3.8 and you are required to run Install3.2.sql you will
  need to use the script in 1.3.8\_scripts and not the one in
  the top level.**

## From Version 3.7 to 3.8 any

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files.
2. If you are using zen cart 1.5.8 or above and have not deleted the old language files see [From Version 3.5.0 to 3.6 any](#3.5.0) below.- Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
     BigRoyalMail\_V3.9.0/images/\* onto your server into:
     YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

     YOUR\_SHOPPING\_CART\_DIRECTORY/images/
   - To apply the latest rates either
     1. Run apr2024Update.sql
        1. **Backup your database before
           running update.**
        2. Login to your zen cart admin
        3. Use Tools > Install SQL Patches
        4. Copy the contents of apr2024Update.sql and paste
           into the text window
            or
           Use the
           Browse button to load apr2024Update.sql into zen cart.
        5. Press send button to execute script
     2. OR Uninstall and reinstall all the Royal mail shipping modules
        you are using.
        **Note:** this will remove all handling fees
        and override changes to country codes you may have made. So please
        note any changes you have made before you begin.
        1. Login to your zen cart admin
        2. Use Admin > Modules > Shipping
        3. For each of the modules installed.
           Green
           dot in sort order: installed and in use.
           Yellow
           dot in sort order: Installed not in use.
        4. Highlight by clicking the module line.
        5. Click Remove Module
        6. Click Remove Module on the confirmation message
        7. Click Install Module
           NB. If the dot after
           status was Yellow you do not need to reinstall as you
           were not using it so skip remaining steps for that
           module.
        8. Modify Enable this shipping option to True to turn
           the module on
        9. If you do not want to display invalid shipping
           options
           Modify Hide Invalid Shipping to True
        10. Check the Handling fee/s and modify if necessary
        11. Click Update
   - If you use printed paper rates
     After You have
     installed all the modules you need.
     Run
     PrintedPapers.sql
     1. **Backup your database before
        running update.**
     2. Login to your zen cart admin
     3. Use Tools > Install SQL Patches
     4. Copy the contents of PrintedPapers.sql and paste
        into the text window
         or
        Use the
        Browse button to load PrintedPapers.sql into zen cart.
     5. Press send button to execute script

## From Version 3.5.0 to 3.6 any

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/user/localization/basic_158_language_customizations/)
4. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
5. Uninstall and reinstall all the Royal mail shipping modules
   you are using.
   **Note:** this will remove all handling fees
   and override changes to country codes you may have made. So please
   note any changes you have made before you begin.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. For each of the modules installed.
      Green
      dot in sort order: installed and in use.
      Yellow
      dot in sort order: Installed not in use.
   4. Highlight by clicking the module line.
   5. Click Remove Module
   6. Click Remove Module on the confirmation message
   7. Click Install Module
      NB. If the dot after
      status was Yellow you do not need to reinstall as you
      were not using it so skip remaining steps for that
      module.
   8. Modify Enable this shipping option to True to turn
      the module on
   9. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   10. Check the Handling fee/s and modify if necessary
   11. Click Update
6. If you use printed paper rates
   After You have
   installed all the modules you need.
   Run
   PrintedPapers.sql
   1. **Backup your database before
      running update.**
   2. Login to your zen cart admin
   3. Use Tools > Install SQL Patches
   4. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   5. Press send button to execute script

## From Version 3.2.1 to 3.4 any

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove EU modules.
   1. Delete the following files
      * rmamteuletter.php
      * rmamteulargeletter.php
      * rmamteuparcel.phpfrom
      YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping
      and
      YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the country codes and Handling fee()s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   After You have
   installed all the modules you need.
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script

## From Version 3.2.0

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove the following files
   1. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmparcelsf.php
   2. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmparcelsf.php
   3. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamasparcel.php
   4. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamasparcel.php
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the Country codes and Handling fee(s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script

## From Version 3.1.?

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove the following files
   1. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket.php
   2. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket500.php
   3. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacket.php
   4. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf.php
   5. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf500.php
   6. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacket.php
   7. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   8. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf500.php
   9. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery1000.php
   10. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery2500.php
   11. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am1000.php
   12. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am2500.php
   13. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   14. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket.php
   15. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket500.php
   16. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacket.php
   17. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf.php
   18. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf500.php
   19. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacket.php
   20. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
   21. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf500.php
   22. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery1000.php
   23. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery2500.php
   24. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am1000.php
   25. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am2500.php
   26. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the Country codes and Handling fee(s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script

## From Version 3.0.1

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove the following files
   1. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm1stpacket.php
   2. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm1stpacketsf.php
   3. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm2ndpacket.php
   4. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm2ndpacketsf.php
   5. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket.php
   6. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket500.php
   7. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacket.php
   8. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf.php
   9. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf500.php
   10. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacket.php
   11. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   12. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf500.php
   13. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery1000.php
   14. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery2500.php
   15. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am1000.php
   16. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am2500.php
   17. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels.php
   18. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   19. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm1stpacket.php
   20. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm1stpacketsf.php
   21. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm2ndpacket.php
   22. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm2ndpacketsf.php
   23. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket.php
   24. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket500.php
   25. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacket.php
   26. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf.php
   27. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf500.php
   28. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacket.php
   29. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
   30. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf500.php
   31. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery1000.php
   32. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery2500.php
   33. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am1000.php
   34. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am2500.php
   35. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels.php
   36. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the Country codes and Handling fee(s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script
9. Run Install3.2.sql to add the Attributes.
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of Install3.2.sql and paste into
      the text window
       or
      Use the Browse
      button to load Install3.2.sql into zen cart.
   4. Press send button to execute script**NB. If you are running zen cart 1.5.7 this
   will generate 2 'Query incomplete: missing closing
   semicolon.' error messages before the final 'Success: 36
   statement(s) processed.' message. These errors are because
   multiline SQL statements are being incorrectly flagged as
   errors.
   This has been fixed in 1.5.7a and above.**

## From Version 3.0.0 or 3.0.0a

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove the following files after you are ready to use the
   new rates. 2nd April 2013 is when the new rates go live
   1. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm1stpacket.php
   2. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm1stpacketsf.php
   3. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm2ndpacket.php
   4. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rm2ndpacketsf.php
   5. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket.php
   6. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket500.php
   7. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacket.php
   8. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf.php
   9. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf500.php
   10. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacket.php
   11. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   12. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf500.php
   13. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery1000.php
   14. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery2500.php
   15. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am1000.php
   16. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmspecialdelivery9am2500.php
   17. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels.php
   18. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels100.php
   19. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels250.php
   20. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels500.php
   21. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm1stpacket.php
   22. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm1stpacketsf.php
   23. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm2ndpacket.php
   24. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rm2ndpacketsf.php
   25. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket.php
   26. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket500.php
   27. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacket.php
   28. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf.php
   29. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf500.php
   30. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacket.php
   31. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
   32. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf500.php
   33. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery1000.php
   34. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery2500.php
   35. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am1000.php
   36. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmspecialdelivery9am2500.php
   37. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels.php
   38. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels100.php
   39. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels250.php
   40. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels500.php
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the Country codes and Handling fee(s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script
9. Run Install3.2.sql to add the Attributes.
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of Install3.2.sql and paste into
      the text window
       or
      Use the Browse
      button to load Install3.2.sql into zen cart.
   4. Press send button to execute script**NB. If you are running zen cart 1.5.7 this
   will generate 2 'Query incomplete: missing closing
   semicolon.' error messages before the final 'Success: 36
   statement(s) processed.' message. These errors are because
   multiline SQL statements are being incorrectly flagged as
   errors.
   This has been fixed in 1.5.7a and above.**

## From Version 2.+

1. If you are using zen cart 1.5.7 or below BigRoyalMail may still work if you do not remove the current language files
2. If you are using zen cart 1.5.8 or above delete all the BigRoyalMail language files from YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping
   * rm1stlargeletter.php
   * rm1stlargelettersf.php
   * rm1stletter.php
   * rm1stlettersf.php
   * rm1stmedparcel.php
   * rm1stmedparcelsf.php
   * rm1stsmlparcel.php
   * rm1stsmlparcelsf.php
   * rm2ndlargeletter.php
   * rm2ndlargelettersf.php
   * rm2ndletter.php
   * rm2ndlettersf.php
   * rm2ndmedparcel.php
   * rm2ndmedparcelsf.php
   * rm2ndsmlparcel.php
   * rm2ndsmlparcelsf.php
   * rmamlargeletter.php
   * rmamlargelettersf.php
   * rmamletter.php
   * rmamlettersf.php
   * rmamparcel.php
   * rmamparcelsf.php
   * rmamtlargeletter.php
   * rmamtletter.php
   * rmamtparcel.php
   * rmamtslargeletter.php
   * rmamtsletter.php
   * rmamtsparcel.php
   * rmpfexpress10.php
   * rmpfexpress24.php
   * rmpfexpress48.php
   * rmpfexpress9.php
   * rmpfexpressam.php
   * rmpfgeconomy.php
   * rmpfgexpress.php
   * rmpfgpriority.php
   * rmpfgvalue.php
   * rmpfiexpress.php
   * rmsmparcel.php
   * rmspecialdelivery.php
   * rmspecialdelivery9am.php
   * rmspecialdeliverysat.php
   * rmspecialdeliverysat9am.php
3. If you have modified and of the files language files and saved
   them to your template these will need changing to 'lang.' files
   and modifying to the zen cart 1.5.8 standard See
   [Zen Cart documentation](https://tutorials.zen-cart.com/dev/code/158_language_files/)
4. Remove the following files
   1. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket.php
   2. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamassmallpacket500.php
   3. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamisfsmallpacket.php
   4. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamisfsmallpacket500.php
   5. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacket.php
   6. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf.php
   7. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmamsmallpacketsf500.php
   8. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacket.php
   9. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketisf.php
   10. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketisf500.php
   11. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf.php
   12. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmsmsmallpacketsf500.php
   13. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels100.php
   14. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels250.php
   15. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/rmstdparcels500.php
   16. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery.php
   17. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery1000.php
   18. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery2500.php
   19. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery9am.php
   20. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery9am1000.php
   21. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/languages/english/modules/shipping/specialdelivery9am2500.php
   22. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket.php
   23. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamassmallpacket500.php
   24. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamisfsmallpacket.php
   25. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamisfsmallpacket500.php
   26. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacket.php
   27. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf.php
   28. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmamsmallpacketsf500.php
   29. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacket.php
   30. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketisf.php
   31. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketisf500.php
   32. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf.php
   33. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmsmsmallpacketsf500.php
   34. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels100.php
   35. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels100.php
   36. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels250.php
   37. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/rmstdparcels500.php
   38. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery.php
   39. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery1000.php
   40. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery2500.php
   41. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery9am.php
   42. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery9am1000.php
   43. YOUR\_SHOPPING\_CART\_DIRECTORY/includes/modules/shipping/specialdelivery9am2500.php
5. Remove all the configuration values

   **Note:** This will remove the configuration
   values from all the Big Royal mail methods and set them to
   uninstalled.

   If you have made any changes to country codes or added
   any handling fees they will be removed so please make a note
   of them so you can reinput them when you have reinstalled
   the modules you require.

   1. Make a note of all the Royal Mail shipping modules
      you are using
      1. Login to your zen cart admin
      2. Use Admin > Modules > Shipping
      3. For each of the modules installed.
         Green
         dot in sort order: installed and in use.
         Yellow
         dot in sort order: Installed not in use.
   2. Run RemoveAll.sql to remove the values from the
      configuration tables.

      **Note:** This will remove the
      configuration values from all the Big Royal mail
      methods and set them to uninstalled.

      If you have made any changes to country codes or
      added any handling fees they will be removed so
      please make a note of them so you can reinput them
      when you have reinstalled the modules you require.

      1. **Backup your database
         before running update.**
      2. Login to your zen cart admin
      3. Use Tools > Install SQL Patches
      4. Copy the contents of RemoveAll.sql and
         paste into the text window
          or
         Use
         the Browse button to load RemoveAll.sql into zen
         cart.
      5. Press send button to execute script
6. Copy the files from BigRoyalMail\_V3.9.0/includes/\* and
   BigRoyalMail\_V3.9.0/images/\* onto your server into:
   YOUR\_SHOPPING\_CART\_DIRECTORY/includes/

   YOUR\_SHOPPING\_CART\_DIRECTORY/images/
7. Reinstall all the Royal mail shipping modules you require.
   1. Login to your zen cart admin
   2. Use Admin > Modules > Shipping
   3. Highlight by clicking the module line.
   4. Click Install Module
   5. Modify Enable this shipping option to True to turn
      the module on
   6. If you do not want to display invalid shipping
      options
      Modify Hide Invalid Shipping to True
   7. Check the Country codes and Handling fee(s) and
      modify if necessary
   8. Click Update
8. If you use printed paper rates
   Run
   PrintedPapers.sql
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of PrintedPapers.sql and paste
      into the text window
       or
      Use the
      Browse button to load PrintedPapers.sql into zen cart.
   4. Press send button to execute script
9. Run Install3.2.sql to add the Attributes.
   1. Login to your zen cart admin
   2. Use Tools > Install SQL Patches
   3. Copy the contents of Install3.2.sql and paste into
      the text window
       or
      Use the Browse
      button to load Install3.2.sql into zen cart.
   4. Press send button to execute script**NB. If you are running zen cart 1.5.7 this
   will generate 2 'Query incomplete: missing closing
   semicolon.' error messages before the final 'Success: 36
   statement(s) processed.' message. These errors are because
   multiline SQL statements are being incorrectly flagged as
   errors.
   This has been fixed in 1.5.7a and above.**

Convert HTML Files to Markdown Format

Upload your HTML files and convert them to clean Markdown syntax with our free online converter.
Features:

    Supports HTML and HTM files
    Preserves document structure
    Converts HTML tags to Markdown
    Handles tables and lists
    Processes inline styles
    Extracts images and links

How to Convert HTML to Markdown:

    Upload or drag & drop your HTML file
    Click "Convert to Markdown"
    Download or copy your markdown content

Frequently Asked Questions
How are HTML tags converted?

What happens to CSS styles?

Is this HTML to Markdown converter free?

How are tables handled?

What about complex HTML elements?

Other Converters:

    [PDF to Markdown](https://file2md.com/pdf-to-markdown)
    [PowerPoint to Markdown](https://file2md.com/powerpoint-to-markdown)
    [Word to Markdown](https://file2md.com/word-to-markdown)
    [Excel to Markdown](https://file2md.com/excel-to-markdown)
    [Image to Markdown](https://file2md.com/image-to-markdown)
    [Audio to Markdown](https://file2md.com/audio-to-markdown)
    [HTML to Markdown](https://file2md.com/html-to-markdown)
    [CSV to Markdown](https://file2md.com/csv-to-markdown)
    [JSON to Markdown](https://file2md.com/json-to-markdown)
    [XML to Markdown](https://file2md.com/xml-to-markdown)
    [Text to Markdown](https://file2md.com/text-to-markdown)

[API Documentation →](https://file2md.com/docs)
[support@file2md.com](mailto:support@file2md.com)