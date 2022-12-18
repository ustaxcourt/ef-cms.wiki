# Configuring EF-CMS at the US Tax Court

This wiki contains documentation which is specific to how the US Tax Court runs EF-CMS, across several environments. Documentation related to individual environments is captured within the repository itself. 

# Security

We are implementing a policy of [rotating secrets every quarter](https://github.com/ustaxcourt/ef-cms/wiki/Rotating-Secrets). 

# Deployments

In order to better document the actual process and history of releases, we are going to be creating a new page for each deployment. For now each will include a timeline of events from start to finish and include any observations or improvements. Each documented deployment will be shared with the entire team after each deployment via Slack once it's complete. 

* [Saturday, August 14th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-08-14-(Saturday)-Deployment)
* [Saturday, August 21st, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-08-21-(Saturday)-Deployment)
* [Saturday, August 28th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-08-28-(Saturday)-Deployment)
* [Saturday, September 11th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-09-11-(Saturday)-Deployment)
* [Saturday, September 18th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-09-18-(Saturday)-Deployment)
* [Wednesday, September 29th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-09-29-(Wednesday)-Deployment)
* [Saturday, October 9th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-10-09-(Saturday)-Deployment)
* [Monday, October 18th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-10-18-(Monday)-Deployment)
* [Saturday, October 23rd, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-10-23-(Saturday)-Deployment)
* [Saturday, October 30th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-10-30-(Saturday)-Deployment)
* [Monday, November 8th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-11-8-(Monday)-Deployment)
* [Tuesday, November 9th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-11-9-(Tuesday)-Deployment)
* [Saturday, November 20th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-11-20-(Saturday)-Deployment)
* [Saturday, December 5th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-12-4-(Saturday)-Deployment)
* [Sunday, December 12th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-12-12-(Sunday)-Deployment)
* [Sunday, December 19th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-12-19-(Sunday)-Deployment)
* [Tuesday, December 28th, 2021](https://github.com/ustaxcourt/ef-cms/wiki/2021-12-28-(Tuesday)-Deployment)
* [Sunday, January 9th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-01-09-(Sunday)-Deployment)
* [Monday, February 14th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-02-14-(Monday)-Deployment)
* [Saturday, February 26th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-02-26-(Saturday)-Deployment)
* [Saturday, March 5th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-03-05-(Saturday)-Deployment)
* [Saturday, March 26th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-03-26-(Saturday)-Deployment)
* [Saturday, April 2nd, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-04-02-(Saturday)-Deployment)
* [Tuesday, April 5th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-04-05-(Tuesday)-Deployment)
* [Saturday, April 16, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-04-16-(Saturday)-Deployment)
* [Saturday, April 23, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-04-23-(Saturday)-Deployment)
* [Saturday, April 30, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-04-30-(Saturday)-Deployment)
* [Wednesday, May 4, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-05-04-(Wednesday)-Deployment)
* [Saturday, May 14, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-05-14-(Saturday)-Deployment)
* [Saturday, May 21, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-05-21-(Saturday)-Deployment)
* [Saturday, June 4th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-06-04-(Saturday)-Deployment)
* [Saturday, June 25th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-06-25-(Saturday)-Deployment)
* [Saturday, July 9th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-07-09-(Saturday)-Deployment)
* [Saturday, July 16th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-07-16-(Saturday)-Deployment)
* [Saturday, August 6th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-06-(Saturday)-Deployment)
* [Thursday, August 11th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-11-(Thursday)-Deployment)
* [Saturday, August 13th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-13-(Saturday)-Deployment)
* [Saturday, August 20th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-20-(Saturday)-Deployment)
* [Saturday, August 27th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-27-(Saturday)-Deployment)
* [Monday, August 29th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-08-29-(Monday)-Deployment)
* [Saturday, September 10th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-09-10-(Saturday)-Deployment)
* [Saturday, September 17th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-09-17-(Saturday)-Deployment)
* [Saturday, October 1st, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-10-01-(Saturday)-Deployment)
* [Tuesday, October 4th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-10-04-(Tuesday)-Deployment)
* [Saturday, October 15th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-10-15-(Saturday)-Deployment)
* [Saturday, October 22nd, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-10-22-(Saturday)-Deployment)
* [Saturday, October 29th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-10-29-(Saturday)-Deployment)
* [Tuesday, November 1st, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-11-01-(Tuesday)-Deployment)
* [Saturday, November 19th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-11-19-(Saturday)-Deployment)
* [Saturday, December 3rd, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-12-03-(Saturday)-Deployment)
* [Saturday, December 10th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-12-10-(Saturday)-Deployment)
* [Saturday, December 17th, 2022](https://github.com/ustaxcourt/ef-cms/wiki/2022-12-17-(Saturday)-Deployment)
