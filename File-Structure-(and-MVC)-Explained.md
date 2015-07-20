#File Structure (and MVC) Explained
The files and code within MyTCG-f3 are organized in an MVC-like structure. If you're not familiar with MVC, this may be a bit disorienting at first! But this is important because it allows you to organize your code in a logical, modular way, and will make everything much easier to maintain in the long run.

## File Tree Overview
* **app**
  * **controllers** - All application logic
  * **models** - All database logic
  * **plugins** - All plugin files
  * **templates** - Your layout templates
  * **views** - Content for each view (or page) of your website
  * **www** - Static pages that don't require custom database or application logic
* **assets** - Static asset files (css, js, images)
  * css
  * js
  * img
* **lib** - Source code for the Fat Free Framework
* **logs** - Your players' logs are stored here!
* **tmp** - Temporary storage and cache for your website
* **vendor** - Source code for other, non-F3 libraries
* _bootstrap.php_ - Handles the default routing behaviors of MyTCG-f3
* _config.ini_ - Customize and configure your MyTCG-f3 here
* _index.php_ - Loads and runs your MyTCG-f3 website