## Что такое Angular?

AngularJS — структурированный фреймворк для динамических web-приложений. Позволяет использовать HTML в качестве языка шаблонов, а так же расширять HTML-синтаксис, чтобы код вашего приложения выглядел кратко и лаконично. Используя Data-binding и Dependency injection (идущие из коробки), вы так же уменьшаете количество своего кода. И все это на браузерном JavaScript и работает с любой серверной технологией.

Angular это то, чем был бы HTML, будь он предназначен для приложений. HTML замечательный декларативный язык для статических документов. Он не содержит многого для создания приложений, и, как результат, построение в нем web-приложений сводится к тому чтобы обмануть браузер, заставив его делать то, что я хочу.

Несоответствия между динамическими приложениями и статическими документами часто решаются следующими способами:

* **библиотеки** - коллекции функций, которые часто используются при создании веб приложений. Вы расширяете свой код и вызываете функции из библиотеки, когда считаете это необходимым. Например, jQuery;
* **фреймворки** - определенные реализации веб-приложений, где ваш код детализирует логику. Фреймворк берет на себя управление и вызывает ваш код в тех случаях, когда ему необходимо сделать что-то специфичное для приложения. Примеры: knockout, sproutcore и т. д.
Angular takes another approach. It attempts to minimize the impedance mismatch between document centric HTML and what an application needs by creating new HTML constructs. Angular teaches the browser new syntax through a construct we call directives. Examples include:

Data binding as in {{}}.
DOM control structures for repeating/hiding DOM fragments.
Support for forms and form validation.
Attaching code-behind to DOM elements.
Grouping of HTML into reusable components.
End-to-end solution
Angular tries to be an end-to-end solution, when building a web application. This means it is not a single piece in an overall puzzle of building a web application, but an end-to-end solution. This makes Angular opinionated about how a CRUD application should be built. But while it is opinionated, it also tries to make sure that its opinion is just a starting point, which you can easily change. Angular comes with the following out-of-the-box:

Everything you need to build a CRUD app in a cohesive set: data-binding, basic templating directives, form validation, routing, deep-linking, reusable components, dependency injection.
Testability story: unit-testing, end-to-end testing, mocks, test harnesses.
Seed application with directory layout and test scripts as a starting point.
Angular Sweet Spot
Angular simplifies application development by presenting a higher level of abstraction to the developer. Like any abstraction, it comes at a cost of flexibility. In other words not every app is a good fit for Angular. Angular was built for the CRUD application in mind. Luckily CRUD applications represent at least 90% of the web applications. But to understand what Angular is good at one also has to understand when an app is not a good fit for Angular.

Games, and GUI editors are examples of very intensive and tricky DOM manipulation. These kinds of apps are different from CRUD apps, and as a result are not a good fit for Angular. In these cases using something closer to bare metal such as jQuery may be a better fit.

An Introductory Angular Example
Below is a typical CRUD application which contains a form. The form values are validated, and are used to compute the total, which is formatted to a particular locale. These are some common concepts which the application developer may face:

attaching data-model to the UI.
writing, reading and validating user input.
computing new values based on the model.
formatting output in a user specific locale.