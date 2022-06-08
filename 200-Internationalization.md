#### [ Notes ](#Notes)
#### [ Steps required to accomplish the task ](#Steps-required-to-accomplish-the-task)
- [ Create messages xlf ](#Create-messages-xlf)
- [ Translate messages xlf ](#Translate-messages-xlf)
  - [ Install XlfAutoTranslate ](#Install-XlfAutoTranslate)
  - [ Translate the file ](#Translate-the-file)

## Notes
- read [Angular Internationalization](https://angular.io/guide/i18n-overview) first
- In the [article](https://github.com/chempkovsky/CS82ANGULAR/wiki/004-CREATING-PROJECTS-TO-START-DEVELOPMENT-for-(Material-UI)#creating-angular-project) we did use the `ng add @angular/localize` command
- In the [00000 Third page of the Wizard](https://github.com/chempkovsky/CS82ANGULAR/wiki/012.1-Auxiliary-Angular-Typescript-Classes-Material-UI#00000-third-page-of-the-wizard)-paragraph we mentioned `Generate localized typescript code`-CheckBox
- As a result we generated Html with `i18n`-attributes
  - for example, open the `src\app\components\phbk-division-view\adlg\phbk-division-view-adlg.component.html`-file
<details>
  <summary>Click to show the code</summary>

````html
<div mat-dialog-actions>
  <button mat-button (click)="onCancel()" cdkFocusInitial i18n="Cancel@@PhbkDivisionViewAdlgComponent.Cancel">Cancel</button>
  <button mat-button (click)="onOk()" i18n="Ok@@PhbkDivisionViewAdlgComponent.Ok">Ok</button>
</div>
````
</details>

- As a result we generated Typescript code with a special dictionaries
  - for example, open the `src\app\components\phbk-division-view\aform\phbk-division-view-aform.component.ts`-file
<details>
  <summary>Click to show the code</summary>

````typescript
...
@Component({
  selector: 'app-phbk-division-view-aform',
  templateUrl: './phbk-division-view-aform.component.html',
  styleUrls: ['./phbk-division-view-aform.component.css']
})
export class PhbkDivisionViewAformComponent implements OnInit, OnDestroy, IEventEmitterPub {

    frases: {[key:string]: string}  = {
        'Not-all-props': $localize`:Not all properties are set@@PhbkDivisionViewAformComponent.Not-all-props:Not all properties are set`,
        'caption': $localize`:Review Division@@PhbkDivisionViewAformComponent.Review-Item:Review Division`,
        'title': $localize`:Select Item@@PhbkDivisionViewAformComponent.SelItem:Select Item`,
        'Not-all-masters': $localize`:Not all masters have been set@@PhbkDivisionViewAformComponent.Not-all-masters:Not all masters have been set`,
        'DivisionId-label': $localize`:Id of the Division@@PhbkDivisionViewAformComponent.DivisionId-label:Id of the Division`,
        'DivisionId-hint': $localize`:Enter Division Id@@PhbkDivisionViewAformComponent.DivisionId-hint:Enter Division Id`,
        'DivisionId-placeholder': $localize`:Id of the Division@@PhbkDivisionViewAformComponent.DivisionId-placeholder:Id of the Division`,
        'DivisionName-label': $localize`:Name of the Division@@PhbkDivisionViewAformComponent.DivisionName-label:Name of the Division`,
        'DivisionName-hint': $localize`:Enter Division Name@@PhbkDivisionViewAformComponent.DivisionName-hint:Enter Division Name`,
        'DivisionName-placeholder': $localize`:Name of the Division@@PhbkDivisionViewAformComponent.DivisionName-placeholder:Name of the Division`,
        'DivisionDesc-label': $localize`:Description of the Division@@PhbkDivisionViewAformComponent.DivisionDesc-label:Description of the Division`,
        'DivisionDesc-hint': $localize`:Enter Enterprise Division Description@@PhbkDivisionViewAformComponent.DivisionDesc-hint:Enter Enterprise Division Description`,
        'DivisionDesc-placeholder': $localize`:Description of the Division@@PhbkDivisionViewAformComponent.DivisionDesc-placeholder:Description of the Division`,
        'EntrprsIdRef-label': $localize`:Id of the Enterprise@@PhbkDivisionViewAformComponent.EntrprsIdRef-label:Id of the Enterprise`,
        'EntrprsIdRef-hint': $localize`:Enter Enterprise  Id@@PhbkDivisionViewAformComponent.EntrprsIdRef-hint:Enter Enterprise  Id`,
        'EntrprsIdRef-placeholder': $localize`:Id of the Enterprise@@PhbkDivisionViewAformComponent.EntrprsIdRef-placeholder:Id of the Enterprise`,
        'EEntrprsName-label': $localize`:Name of the Enterprise@@PhbkDivisionViewAformComponent.EEntrprsName-label:Name of the Enterprise`,
        'EEntrprsName-hint': $localize`:Enter Enterprise Name@@PhbkDivisionViewAformComponent.EEntrprsName-hint:Enter Enterprise Name`,
        'EEntrprsName-placeholder': $localize`:Name of the Enterprise@@PhbkDivisionViewAformComponent.EEntrprsName-placeholder:Name of the Enterprise`,
    }

    @Output('before-submit') beforeSubmit = new EventEmitter();
    ...
````
</details>

## Steps required to accomplish the task
### Create messages xlf
- in terminal of the project run the command
````
ng extract-i18n --output-path src/locale
````
the `src\locale\messages.xlf`-file will be created

### Translate messages xlf
- read the [article](https://github.com/danjor/google-translate-xlf) first

#### Install XlfAutoTranslate
- run the command
````
npm install -g xlf-auto-translate
````

#### Translate the file
- in **terminal of the project** run the command
````
xlf-auto-translate -i src/locale/messages.xlf -o src/locale/messages.ru.xlf -f en -t ru
````
the `src\locale\messages.ru.xlf`-file will be created
