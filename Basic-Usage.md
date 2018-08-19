## Installing

This is a _Chrome_ Browser Extension. To install this extension, please follow the instructions in the [README](https://github.com/erichgoldman/disposable-email-helper).

## Regular Usage

The only user interface for this extension is via the context menu (i.e., right click menu) on text fields. This extension will not work on pseudo-text fields. When you want to use your default or a random disposable email address, simply right click inside of the field and there will be a context menu options titled _Disposable Email Helper_. All of the options are then presented in the sub-menu.

More details and features will be explained in the below sections.

Please note, there is no _Browser Action_ or _Page Action_, you will not see an icon for this extension next to or inside of the address bar in your browser. 

## Basic Troubleshooting

If you run into any issues, please first try disabling all other extensions to determine if there is a conflict with another extension. If you find there is trouble on a specific page, please make a note of it when you [open an issue](https://github.com/erichgoldman/disposable-email-helper/issues/). Check for existing issues to avoid duplicates before posting your problem or question.

If the extension is installed properly, when you right click inside of a text field (e.g., like the search box on google.com) you should see a menu options titled _Disposable Email Helper_. If you do not, this likely means there was an error loading the extension. If you are experienced using your browsers' developer tools there should be an error message in the extension's background page you can provide for troubleshooting.

To check if your browser encountered a problem when installing the extension visit [chrome://extensions](chrome://extensions) in your address bar and look for error messages for _Disposable Email Helper_.

Please note, the extension is not configured to work on local pages (e.g., if the address starts with `file:///`). In addition, if the extension does not show up when you are `InCognito` or "Private" mode, then please [check your settings](http://www.tomsguide.com/faq/id-2384484/enable-disable-chrome-extensions-incognito-mode.html) to ensure you allow the extension to run in those modes.

## Basic Interface

The below image shows the _Disposable Email Helper_ in action. The user has right clicked on the field requesting the user to input an email address in order to receive a newsletter. The context menu for _Disposable Email Helper has a few menu options that allow you to automate using select disposable email services. 

[[images/basic-menu-01.png]]

Now, let's zoom in and talk about each of the options

[[images/numbered-menu-options.png]]

Let's go through each option

**Option ①**: When you select this option, it will input the default email address. It is useful to use a default email address if you want something you can come back to later. The default name is `john_smith`, but you should change this to something unique for you to avoid collisions with other users and reduce the amount of junk in your disposable email account's inbox. Please note that disposable email boxes are **not private** and anyone who can guess or chooses to enumerate all possible strings for email inboxes can see any messages in the email inbox. These services only provide _security by obscurity_ - so use something long and unique if you want to reduce the likelihood of someone tracking your activity. The default username will be the same, no matter what service you choose. For example, if you select the name `john_doe` it will always be the default regardless of the service and domain ending (e.g., `john_doe@example.com`, `john_doe@fake.com`). You can always change your default name at any time and revert back to an old one if you choose, but the browser extension _does not_ store a history of default names used.

**Option ②**: The second menu option will insert a random email address using the currently configured disposable email service. Once you select this menu option, (1) the email address will be inserted into the active text field (2) a new email address will be generated and will replace this entry (3) the email address which was just inserted will be added to the top of the history list so it can be reused again later.

**Option ③**: The _Manage Settings_ option will bring up the browser extensions setting pages. On the settings page you can select the disposable email service you would like to use and set the default name.

**Option ④**: The _Clear History_ option will delete all of the random email address in the history list. This is useful if you want to reduce a trail of the random disposable email address you have used. Please note the following (a) You must still manually delete your browser history if you want to remove evidence from within the browser of the mailboxes you have used (b) Clearing your browser history *will not* have any impact on the history in the extension, you must always manually clear both separately. 

## Email History Functionality

[[images/context-menu-showing-history-highlight.png]]

Every time that you use a random email address, it will be added as a history option. The extension will remember the last five (5) used email addresses. Please note, that switching to a new disposable email service will not change the service associated with a history entry. As you can see in the screenshot, the current service is set to use `@dispostable.com`, but each of the history entries (inside the blue rectangle) show the service which was active when the history entry was created.

If you reuse a historical entry, it will be moved to the top of the list so it is easier to find next time. You can also manually clear the history at any time using the _Clear History_ menu option described in the previous section. It is not possible to delete a single entry from the list. Please also note that if you have enabled your browser's history (i.e., `chrome://history`), you can still find the email inboxes you have used previously. If you do not want this record to be preserved, delete your browser history.

