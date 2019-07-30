OpenSALT is configured using a docker-compose.yaml file to load global variables into the various containers. To keep this file clean and secure, it is recommended that the values be set in a custom `.env` file which we create when installing the application. Listed below are the default configuration settings and their uses:

## Default Configuration Values

### Session and Server Configuration

* SESSION_MAX_IDLE_TIME - Sets the maximum age of session cookies.
* ATTACHMENT_URL_PREFIX - Sets the directory into which attachments will be saved.
* LOCAL_FILESYSTEM_PATH - The local server file path.

### MySQL configuration

To set the location of the MySQL database use the environment variables

 - MYSQL_HOST - Hostname to connect to the database
 - MYSQL_PORT - *(optional)* Port number to use to connect to the database
 - MYSQL_DATABASE - Name of the database schema
 - MYSQL_USER - Username used to connect to the database
 - MYSQL_PASSWORD - Password used to connect to the database

### Secrets configuration

A couple secrets are required for creating secure tokens

 - APP_SECRET - Should be a long random string
 - COOKIE_SECRET - Should be a different long random string

### Branding configuration

OpenSALT can have some branding associated with it

 - BRAND_LOGO_URL - *(optional)* URL to the logo shown to the right of the OpenSALT logo
 - BRAND_LINK_URL - *(optional)* URL that the brand logo will use when clicked
 - BRAND_LOGO_STYLE - *(optional)* An embedded style that will be added to the **img** tag of the logo
 - BRAND_LINK_STYLE - *(optional)* An embedded style that will be added ot the **a** tag wrapping the logo

## Optional Features

### Email Notifications
_For detailed explanation of these settings, see [this article](https://symfony.com/doc/current/reference/configuration/swiftmailer.html#port)_

- MAILER_TRANSPORT - The transport method for messages. Valid options include `smtp`, `gmail`, `mail`, `sendmail` or `null`
- MAILER_HOST - SMTP Host
- MAILER_AUTH_MODE - Valid values are `plain`, `login`, `cram-md5`, or `null`
- MAILER_USER - If authentication is required
- MAILER_PASSWORD - If authentication is required
- MAILER_PORT - Default: 25 or 465 (depending on encryption)

### Commenting

OpenSALT uses the [jQuery Comments](http://viima.github.io/jquery-comments/) bundle to allow editors to comment on and upvote published frameworks.

  - COMMENTS_FEATURE - Set to `always-active` to enable, the default is `inactive`
  - COMMENT_ATTACHMENTS - Allow for the addition of small attachments to comments. Set to `always-active` to enable, the default is `inactive`.

**Note: in order for this configuration to work, the [LOCAL_FILESYSTEM_PATH](Configuring-OpenSALT#default-configuration-values_session-and-server-configuration) constant must be set to a directory which is reachable by the server.

### Mail Service/Self-Service Add a User

OpenSALT can allow users to self-create an organization and acccount, then email them when that account has been authorized by a super-user of the site on the User management page /admin/user/ where an option to Approve will appear. By default accounts created in this way are suspended upon creation, and cannot Comment until approved.

 - CREATE_ACCOUNT_FEATURE - always-active or leave empty (turns on "create account" text on public /cfdoc
 - USE_MAIL_FEATURE - always-active or leave empty
 - MAILER_HOST - for example, smtp.sendgrid.com
 - MAILER_USER - the account for your mail service
 - MAILER_PASSWORD - the password for your user. This is stored just on the server configuration level so should be safe
 - MAIL_FEATURE_FROM_EMAIL - the account that your users will see the email is from
 - MAILER_AUTH_MODE - usually 'login'
 - MAILER_PORT - make sure there are no conflicts 
 - MAILER_TRANSPORT: (often SMTP)
OpenSALT instance with this feature active: http://frameworks.act.org

### Realtime notifications

OpenSALT can use Google's [Firebase](https://firebase.google.com/) realtime database to update editors in real-time.

Read the [Firebase documentation](Reference/Firebase) file to see how to configure it.

  - FIREBASE_API_KEY
  - FIREBASE_AUTH_DOMAIN 
  - FIREBASE_DB_URL 
  - FIREBASE_PROJECT_ID
  - FIREBASE_CLIENT_ID 
  - FIREBASE_CLIENT_EMAIL 
  - FIREBASE_PRIVATE_KEY

### CASE Network Authentication
If your application requires framework definitions from the CASE Network's authenticated service, complete the following settings:

- CASE_NETWORK_CLIENT_ID - Provided by CASE
- CASE_NETWORK_CLIENT_SECRET - Provided by CASE
- CASE_NETWORK_TOKEN_ENDPOINT - The authentication server. 
   * Defaults to `https://oauth2-case.imsglobal.org/oauth2server/clienttoken`
- CASE_NETWORK_SCOPE - The authorization scope provided by CASE. 
   * Defaults to `http://purl.imsglobal.org/casenetwork/case/v1p0/scope/all.readonly`

### ReCaptcha
OpenSALT authentication can be secured with the use of [Google's ReCaptcha](https://www.google.com/recaptcha/intro/v3.html). To use your ReCaptcha API credentials, configure the following settings with the values provided by Google:

- GOOGLE_CAPTCHA_SITE_KEY
- GOOGLE_CAPTCHA_SECRET_KEY

### Amazon Web Services

If you prefer your application to store it's files in AWS cloud storage rather than local, configure the following settings:

* BUCKET_PROVIDER - Set to `S3` for AWS access.
* AWS_ACCESS_KEY_ID - From your AWS Dashboard
* AWS_SECRET_ACCESS_KEY - From your AWS Dashboard
* AWS_S3_PREFIX - A prefixing directory into which you want to store files inside the AWS bucket.
* AWS_S3_REGION - Select the region closest to your application.
* AWS_S3_BUCKET - The name of the AWS bucket to use

### Additional Fields

For the purpose of increasing presentation appeal, OpenSALT allows for additional fields in release 2.2. To add additional fields to CfItem, navigate to /additionalfield as a logged in SuperUser and add a field with LsItem in the dropdown.

Any additional fields will automatically be added to the spreadsheet export file and be read by the Spreadsheet Update feature. At this time additional fields for LsDoc and LsAssociation are not supported on the UI or backend. 
