# Description

Angular CC Library forked for validation and formating of input parameters

# Demo
1. Clone repo
2. run `npm install`
3. run `npm run dev`
4. visit `http://localhost:4200`

# Usage

## Installation
```shell
npm install ng-betalabs-creditcard --save
```

## Formating Directive
On the input fields, add the specific directive to format inputs. 
All fields must be `type='tel'` in order to support spacing and additional characters

```javascript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { CreditCardDirectivesModule } from 'angular-cc-library';

import { AppComponent } from './app.component';

@NgModule({
    imports: [BrowserModule, FormsModule, CreditCardDirectivesModule],
    declarations: [AppComponent],
    bootstrap: [AppComponent]
})
export class AppModule {
}
```

**Credit Card Formater**
* add `ccNumber` directive:
```html
<input id="cc-number" type="tel" autocomplete="cc-number" ccNumber>
```
* this will also apply a class name based off the card `.visa`, `.amex`, etc. See the array of card types in `credit-card.ts` for all available types

**Expiration Date Formater**
Will support format of MM/YY or MM/YYYY
* add `ccExp` directive:
```html
<input id="cc-exp-date" type="tel" autocomplete="cc-exp" ccExp>
```

**CVC Formater**
* add `ccCvc` directive:
```html
<input id="cc-cvc" type="tel" autocomplete="off" ccCVC>
```

### Validation
Current only Model Validation is supported.
To implement, import the validator library and apply the specific validator on each form control

```javascript
import { CreditCardValidator } from 'angular-cc-library';

@Component({
  selector: 'app',
  template: `
    <form #demoForm="ngForm" (ngSubmit)="onSubmit(demoForm)" novalidate>
        <input id="cc-number" formControlName="creditCard" type="tel" autocomplete="cc-number" ccNumber>
        <input id="cc-exp-date" formControlName="expirationDate" type="tel" autocomplete="cc-exp" ccExp>
        <input id="cc-cvc" formControlName="cvc" type="tel" autocomplete="off" ccCvc>
    </form>
  `
})
export class AppComponent implements OnInit {
  form: FormGroup;
  submitted: boolean = false;

  constructor(private _fb: FormBuilder) {}

  ngOnInit() {
    this.form = this._fb.group({
      creditCard: ['', [<any>CreditCardValidator.validateCCNumber]],
      expirationDate: ['', [<any>CreditCardValidator.validateExpDate]],
      cvc: ['', [<any>Validators.required, <any>Validators.minLength(3), <any>Validators.maxLength(4)]] 
    });
  }

  onSubmit(form) {
    this.submitted = true;
    console.log(form);
  }
}
```

# Tabela de bandeiras (Betalabs)

A bandeira sai de `src/shared/credit-card.ts`: vence a **primeira bandeira da lista** que tem um
prefixo casando com o começo do número (Visa vem antes de Elo, por exemplo). Número sem bandeira
reconhecida é recusado pelo `validateCCNumber` ("número do cartão inválido" no checkout), e nada
chega ao gateway.

Publicar uma versão nova no npm faz ela entrar sozinha no próximo deploy do `Engine-Checkout`
(o `package.json` dele pede `^1.4.x` e o deploy roda `npm install`). Publicar só quando o deploy
do checkout puder ser acompanhado.

## Histórico

- **1.4.3**: faixas Elo `506699–506778` e `509000–509999` completas. A lista tinha 117 prefixos
  faltando (ex.: vale com BIN 509887 dava número inválido). O comentário no fim da lista do Elo
  sempre registrou as faixas inteiras; a referência mantida `credit-card-type` (Braintree) diz o
  mesmo. Nenhum outro prefixo mudou de bandeira (conferido de 100000 a 999999 contra a 1.4.2).
- **1.4.2**: Diners Club 300–305 com 16 dígitos.

O `npm test` (Karma) está quebrado desde antes da 1.4.3: a configuração do webpack usa
`module.loaders`, que o webpack 4 instalado não aceita. A 1.4.3 foi conferida gerando o pacote
(`npm run ngc-build`) e rodando as regras do spec contra `lib/` no Node.

# Inspiration

Based on Stripe's [jquery.payment](https://github.com/stripe/jquery.payment) plugin but adapted for use by Angular2

# License

MIT
