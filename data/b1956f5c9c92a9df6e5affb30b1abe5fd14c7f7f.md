# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LocaleGeo/searchLocale.spec.ts >> Locale translations >> Should display correct translations for specified locale and timezone
- Location: tests/LocaleGeo/searchLocale.spec.ts:17:9

# Error details

```
Error: Search button text is equal to: "Buscar con Google"

expect(locator).toHaveText(expected) failed

Locator: getByRole('button', { name: 'Buscar con Google' })
Expected: "Buscar con Google"
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Search button text is equal to: "Buscar con Google" with timeout 10000ms
  - waiting for getByRole('button', { name: 'Buscar con Google' })

```

```yaml
- navigation:
  - link "Gmail":
    - /url: https://mail.google.com/mail/
  - link "Busca Imágenes":
    - /url: https://www.google.com/imghp?hl=es-419
    - text: Imágenes
  - button "Apps de Google"
  - link "Acceder":
    - /url: https://accounts.google.com/ServiceLogin?hl=es-419&passive=true&continue=https://www.google.com/&ec=futura_exp_og_so_72776762_e
- img "Google"
- search:
  - status
  - alert
  - button "Agregar archivos o herramientas, y seleccionar un modelo"
  - combobox "Buscar"
  - button "Búsqueda por voz"
  - button "Búsqueda por imagen"
  - button "Modo IA"
  - button "Crear imágenes"
  - button "Preguntar sobre archivos"
  - button "Generar ideas"
  - button "Voy a tener suerte"
- text: "Google disponible en:"
- link "English":
  - /url: https://www.google.com/setprefs?sig=0_3OM-prMphqSPKybkIW9YP8mxVtA%3D&hl=en&source=homepage&sa=X&ved=2ahUKEwiw-p_7p9-YAxXdGjQIHfXNAE0Q2ZgBegQIARAm
- contentinfo:
  - link "Sobre Google":
    - /url: https://about.google/?utm_source=google-US&utm_medium=referral&utm_campaign=hp-footer&fg=1
  - link "Publicidad":
    - /url: https://www.google.com/intl/es-419_us/ads/?subid=ww-ww-et-g-awa-a-g_hpafoot1_1!o2&utm_source=google.com&utm_medium=referral&utm_campaign=google_hpafooter&fg=1
  - link "Negocios":
    - /url: https://www.google.com/services/?subid=ww-ww-et-g-awa-a-g_hpbfoot1_1!o2&utm_source=google.com&utm_medium=referral&utm_campaign=google_hpbfooter&fg=1
  - link "Cómo funciona la Búsqueda":
    - /url: https://google.com/search/howsearchworks/?fg=1
  - 'link "Nuestra tercera década de acción climática: únete"':
    - /url: https://sustainability.google/intl/es-419/?utm_source=googlehpfooter&utm_medium=housepromos&utm_campaign=bottom-footer&utm_content=
  - link "Privacidad":
    - /url: https://policies.google.com/privacy?hl=es-419&fg=1
  - link "Condiciones":
    - /url: https://policies.google.com/terms?hl=es-419&fg=1
  - button "Configuración"
```

# Test source

```ts
  1  | import { expect, test } from '@playwright/test';
  2  | import { HomePage } from '../../pages/Google/homePage';
  3  | import { AnnotationType } from '../../utils/annotations/AnnotationType';
  4  | import * as allure from 'allure-js-commons';
  5  | 
  6  | const locale = process.env.LOCALE ? process.env.LOCALE : 'en-US';
  7  | 
  8  | // eslint-disable-next-line @typescript-eslint/no-require-imports
  9  | const localeInfo = require(`../../data/${locale}.json`);
  10 | 
  11 | test.describe('Locale translations', () => {
  12 |     test.use({
  13 |         locale: locale,
  14 |         timezoneId: localeInfo.timezoneId,
  15 |     });
  16 | 
  17 |     test('Should display correct translations for specified locale and timezone', {
  18 |         tag: ['@LocaleGeo'],
  19 |     }, async ({ page }) => {
  20 |         await allure.feature('Locale Geo');
  21 |         await allure.suite('Google');
  22 |         const homePage = new HomePage(page);
  23 |         //Go to google home page in the locale
  24 |         await homePage.goTo();
  25 |         const assertDescription = `Search button text is equal to: "${localeInfo.googleSearch}"`;
  26 |         //Add the assertion to the html reporter
  27 |         await homePage.addStepWithAnnotation(AnnotationType.Assert, assertDescription, async () => {
  28 |             //Check that the google search includes the translated text
> 29 |             await expect(homePage.googleSearch.locator, assertDescription).toHaveText(localeInfo.googleSearch);
     |                                                                            ^ Error: Search button text is equal to: "Buscar con Google"
  30 |         });
  31 |     });
  32 | });
  33 | 
  34 | 
```