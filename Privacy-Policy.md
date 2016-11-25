## Translation Services

**TAO Translator** uses third party translation services to provide translations. For this purpose, it collects from the user and transfers to the service the following information:

- *source language*, selected by the user;
- *target language*, selected by the user;
- *text*, entered by the user.

Transfer of the information happens when user presses *Translate* button. A secure (HTTPS) connection is used whenever possible.

**TAO Translator** does not collect or transfer any other information, either anonymous or personally identifiable, except for the information stated above and in the [In-App Analytics](#in-app-analytics) section. However, third party translation services might collect additional information. If you'd like to know what information is collected by a third party translation service, please, consult Privacy Policy of the corresponding service. For your convenience, links to the Privacy Policy of all supported third party translation services are provided below:

- [**Google** Privacy Policy](https://www.google.com/intl/en/policies/privacy/)
- [**Microsoft Translator** Privacy Statement](https://www.microsoft.com/privacystatement/en-us/Translator/Default.aspx)
- [**Yandex** Privacy Policy](https://legal.yandex.com/confidential/)


## In-App Analytics

TAO Translator contains application usage analytics functionality that can collect information about the actions performed in the application, application errors, and some information about your device. This information is processed by a third party analytics service, [Amplitude Analytics](https://amplitude.com/). No personally identifiable information is sent. Collected information will be used solely for the purpose of improving TAO Translator, fixing errors, and analysing application usage.

The following information can be sent:

1. *Information about TAO Translator*: application version, and selected settings.
2. *Information about your device*: device manufacturer and model, operating system name and version.
3. *Information that may be considered "sensitive"* by certain users: device country and language, operator name.
4. *Additional information*, depending on the actions performed: see the table below.

**TAO Translator** users may opt-out from sending some of the information by choosing one of the three options in the application settings:

- "Yes, enable full analytics" - enables full analytics;
- "Enable only error reporting" - enables error reporting only;
- "No, I don't want to help" - enables minimal analytics.

When minimal analytics option is selected, no information that may be considered "sensitive" is sent. The table below provides more details about what events are sent when different options are selected.

| Event | Additional information | Full analytics | Error reporting only | Minimal analytics | Queued¹ |
|-------|------------------------|:--------------:|:--------------------:|:-----------------:|:-------:|
| First start after initial installation | --- | X | X | X | no |
| First start after updating | Last known application version before the upgrade | X | X | X | no |
| Application start | --- | X |  |  | yes |
| *Translate* buton is pressed | Selected translation service, source and target language, length of the source text | X |  |  | no |
| Keep Alive² | Sent no more than once a day and only if at least one translation was performed |  | X | X | no |
| Error message is displayed | Error message, translation service, source and target language, length of the source text | X | X |  | no |
| Application close | --- | X |  |  | yes |
| Check for Updates (Nokia N9 and Symbian only)³ | --- | X |  |  | yes |
| Application is invoked through sharing text (BlackBerry 10 only) | --- | X |  |  | yes |

¹ - non-queued events are sent immediately as they occur. Queued events, on the other hand, are delayed and sent together with the first non-queued event.  
² - starting from v1.3.4.  
³ - starting from v1.3.1.

In addition to this Privacy Policy, you can consult End User Information section of [Amplitude Analytics Privacy Policy](https://amplitude.com/privacy) to see how they deal with the data that we send to them.

***

This Privacy Policy was last updated on *25.11.2016* and is subject to change without prior notice.
