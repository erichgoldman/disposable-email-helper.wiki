## How to access options

This browser extension has a few options which you can configure. The easiest way to access the options is by using the [_Manage Settings_ context menu](https://github.com/erichgoldman/disposable-email-helper/wiki/Introduction-and-Basic-Usage#basic-interface) as described in the basic usage. It is also possible to visit [`chrome://extensions`](chrome://extensions) in your address bar, select _Disposable Email Helper_ and then find the manage settings button from there.

In either case, you will see a pop up like the following:

[[images/menu-options-01.png]]

## Saving Options

You **MUST** manually save after making any changes in order for those changes to be changed. When you have configured the options the way you like, ensure that you click the _Save Changes_ button. You may need to refresh any open tabs for the changes to take effect, but usually refreshing is not necessary. If the save completed successfully, you will see a message in a green background pop up above the save button for a few seconds.

[[images/changed-default-email-01.png]]

## Anonymous Email Service

This drop down menu is used to select which service you want to use for your disposable email needs. It is up to you to determine which service meets your needs, which service you trust, etc. The authors of the extension make no warranties and provide no endorsements for any of the services. If you are a developer, you can also add additional services. You may also find that certain services are blocked on your local network or that frequently switching between services provides some benefit. Some of these providers are well known and may be blocked by the websites on which you are trying to use the extension.

### Only show sites which support HTTPS

It is important to remember that many of these services are convenience, not security oriented. Not all services use TLS/HTTPS to protect your communications. When a service does not use TLS/HTTPS that means that an attacker, ISP, school, etc. can view the plaintext of the pages you load and could also possibly modify the contents. If you want to be more secure, ensure that you check this check box and only use secure connections.

[[images/menu-secure-only-01.png]] [[images/menu-secure-only-02.png]]


## Default Email

In the field, you can set the user portion of the email that you would like to use for your default. The default email address is described in more detail in the [basic usage](https://github.com/erichgoldman/disposable-email-helper/wiki/Introduction-and-Basic-Usage#basic-interface) section. The domain name used will always be set the current disposable email address service selected in the [drop down above](#anonymous-email-service).

