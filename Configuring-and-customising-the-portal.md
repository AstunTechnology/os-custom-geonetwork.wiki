The following changes are made via the admin console to customise the default geonetwork install (when logged in as admin). All other settings are currently set to the default values.

## Schemas

* Navigate to admin console -> metadata and templates
* Select `iso19139.gemini23` and click "Load templates for selected standards" and then "Load samples for selected standards" if required.
* Repeat as desired for other standards

## Settings

* Navigate to admin console -> settings and then select "Settings" in the left-hand list and change:
* Catalog description:
  * Catalog name (Data catalogue)
  * Organization (Ordnance Survey)
* Catalog server:
  * Host (osmetadata.com)
  * Preferred Protocol (https)
  * Port (443)
  * Secure Port (443)
  * Timezone (Europe/London)
* Feedback:
  * Email (metadata@astuntechnology.com)
  * SMTP host (email-smtp.eu-west-2.amazonaws.com)
  * SMTP port (587)
  * User name (AKIARXTK4SOLAKHQ5O4V)
  * Password (_redacted_)
  * Use TLS (checked)
  * Ignore errors caused by the mail server's SSL certificate (checked)
* User self-registration:
  * Enable self-registration (checked)
* User feedback:
  * Enable feedback (checked)
* Search statistics:
  * Enable (checked)
* INSPIRE:
  * INSPIRE (checked)
  * INSPIRE search panel (checked)
* Harvester:
  * Allow editing on harvested records (checked)
  * Disabled harvester protocols- filesystem
* Metadata configuration:
  * Remove schema location for validation (checked)
* Security:
  * Password Min. Length: 10
  * Password Max. Length: 99
  * Password restrictions (checked)
  * Regex pattern for password enforcement: `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?!.*(012|123|234|345|456|678|789|abc|bcd|cde|def|efg|ghi|hij|ijk|klm|lmn|mno|opq|pqr|qrs|rst|stu|tuv|uvw|vwx|wxy|xyz|qwe|wer|ert|rty|tyu|yui|uio|iop|asd|sdf|dfg|fgh|ghj|hjk|jkl|zxc|xcv|cvb|vbn|bnm))(?!.*([\w\d])\2{2,}).*$`
* Resource identifier prefix:
  * Resource identifier prefix (https://osmetadata.astuntechnology.com/geonetwork/srv/resources)

## Logos

* Navigate to admin console/settings and choose Logo from the list on the left
* Click "Choose or drop images here" and upload https://github.com/AstunTechnology/os-custom-geonetwork/blob/main/images/logo.png
* Repeat for https://github.com/AstunTechnology/os-custom-geonetwork/blob/main/images/OS-favicon.jpg
* For the main OS logo, select the "use it for the node" icon (first on the left in the group of three)
* For the favicon, select "use it for the node favourite icon" icon (second on the left in the group of three)

## Thesauri

* By default the following thesauri should be loaded when as part of the deployment:
  * INSPIRE service taxonomy: http://geonetwork-opensource.org/inspire-service-taxonomy
  * GEMET - INSPIRE themes: http://inspire.ec.europa.eu/theme
  * GEMET concept thesaurus: http://geonetwork-opensource.org/gemet
* To add new thesauri to the deployment, add them to the appropriate folder in https://github.com/AstunTechnology/os-custom-geonetwork/tree/main/thesauri/external/thesauri (eg if the type is **Theme** add them to the `theme` folder, otherwise create new folders for types from the code list
