#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Install Nginx ](#Install-Nginx)
- [ Modify angular json ](#Modify-angular-json)
- [ Modify app component html ](#Modify-app-component-html)

## Notes
- We are going to run an angular application under Docker and Nginx is one of the web servers that should be used for this. Let's do short tests to understand the behavior of the localized application and what settings we should apply. 
- First, we will install Nginx in our virtual or network environment.
- Second, we modify `angular.json` to unify the settings.
  - there are two different subsection under `projects:AngularPhonebook:i18n`
    - `"sourceLocale": "en-US",`
    - `"locales": { "ru": { "translation": "src/locale/messages.ru.xlf", "baseHref": "" } }`
    - read [sourceLocale Reminder](https://github.com/chempkovsky/CS82ANGULAR/wiki/200-Internationalization#sourceLocale-Reminder)
      - we will replace `"en-US"` with `"en"`
  - We will add `"deployUrl": ...` for each locale of the app
- Third, we modify app.component.html to add a locale switcher.

## Steps required to accomplish the task
### Install Nginx
- go to [download page](https://nginx.org/en/download.html) and follow the instructions.
  - we installed Nginx for windows. 
    - You can use the distribution kit for another operating system.
      - `nginx.conf` is the only file we will be working with.
    - Of course, some folder paths will be different, but it does not hurt to understand the essence.

### Modify angular json

#### Modify projects:AngularPhonebook:i18n section
- the new version will be as follows:

<details>
  <summary>Click to show the code</summary>

````json
      "i18n": {
        "sourceLocale": {
          "code": "en",
          "baseHref": "en"
        },
        "locales": {
          "ru": {
            "translation": "src/locale/messages.ru.xlf",
            "baseHref": "ru"
          }
        }
      },
````
</details>

#### Modify projects:AngularPhonebook:architect:build:configurations section
- the new version will be as follows:

<details>
  <summary>Click to show the code</summary>

````json
            "ru": {
              "localize": ["ru"],
            },            
            "en": {
              "localize": ["en"],
            }            
````
</details>

### Modify app component html
