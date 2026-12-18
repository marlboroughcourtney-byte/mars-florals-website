# Mars Florals website

Website for Mars Florals, a Perth wedding and event florist.

**Live site:** https://www.marsflorals.com.au

## Run it on your computer

1. Install Node.js 18 or newer.
2. In this folder, run `npm start`.
3. Open http://localhost:3000

## Update the live site

The site is hosted on AWS: the files are stored in S3 and served through CloudFront.

1. Upload the changed pages, `css/`, `js/` or `images/` files to the S3 bucket
   `mars-florals-site-428270342447`.
2. In CloudFront, clear the cache for distribution `E19AFZP0BIB5FW` (invalidate `/*`).

Never upload `data/`, because it holds customers' personal details.

## Enquiry form

On the live site, the enquiry form opens the visitor's email app with a message to
marsflorals@outlook.com. The enquiry only arrives if the visitor presses Send.
