# Background

In 2025-2026, the [WICG](https://wicg.io/) drafted and implemented [a new browser restriction called "Local Network Access"](https://wicg.github.io/local-network-access/) which impacts the way plugins like QZ Tray work with the browser.

Although the WICG provided an [open forum](https://github.com/WICG/local-network-access) for plugin authors -- such as QZ Industries, LLC -- little effort has been made by the WICG group to offer [graceful suppression](https://github.com/WICG/local-network-access/issues/38), [manual triggering](https://github.com/WICG/local-network-access/issues/44) or [detection](https://github.com/WICG/local-network-access/issues/69) in a usable form.

Starting on [April 7th, 2026](https://chromiumdash.appspot.com/schedule), nearly every Chrome browser will roll out with a pop-up that blocks QZ Tray from connecting.

> 🗨️ *"example.com wants to..."*
>
> 🖥️ *"Access other apps and services on this device"*
>
> 🖥️ *"Access other devices on your local network"*

# Summary

The implementation of Local Network Access (LNA) in Chrome 147 and higher changes how web applications interact with locally installed applications like QZ Tray.

Previously, a website could silently open a WebSocket connection to localhost, however, starting with [Chrome 147 (April 2026)](https://chromiumdash.appspot.com/releases), modern security policies now treat these connections as a security risk and will prompt the user.

<img width="693" height="426" alt="LNA Request" src="https://github.com/user-attachments/assets/c1759af5-9ddd-4f18-bc7d-91354c583f44" />

Blocked connections will need to explicitly grant permission for connections to succeed:

<img width="621" height="517" alt="Blocked connection" src="https://github.com/user-attachments/assets/f02a539e-4db4-4c19-87f2-1c4e6116bcfe" />

* ⚠️ **WARNING**: Ignoring this pop-up three time is equivalent to clicking "block"!


# Impact on QZ Tray Connections

1. Chrome (and Chromium-based browsers) have been the most aggressive in rolling out LNA restrictions.  Starting with Chrome 147, Chrome no longer allows "public" websites to silently connect to "private" addresses (like QZ Tray on localhost).
   * Chrome explainer: https://developer.chrome.com/blog/local-network-access
1. Firefox has a similar permission prompt, but with a checkbox to "remember this decision".
   * Firefox explainer: https://support.mozilla.org/en-US/kb/control-personal-device-local-network-permissions-firefox
1. Safari has not made any official announcement however Apple [already imposes Local Network restrictions](https://support.apple.com/guide/mac-help/control-access-to-your-local-network-on-mac-mchla4f49138/mac) at the OS-level.

Due to [lack of flexibility by the WICG](#background), mitigation is challenging.
* Exceptions can **ONLY** be made at the domain level
* **NO** viable mechanism to "whitelist" QZ Tray at install time

# Mitigation

For ordinary end-devices, please consider adding an explainer message. 
   ```js
   // example only
   qz.websocket.connect()
   .catch(err => {
       if(err.message.indexOf("Unable to establish connection") !== -1) {
           alert(err.message + "\nEnsure your browser has 'Apps on this device' toggled on.");
       }
   });
   ```


 * 💡 **NOTE**: There are no LNA-specific changes to `qz-tray@2.2.6`.  Any future API changes as they pertain to LNA can be tracked here: [#1382](https://github.com/qzind/tray/issues/1382).

### Insecure Pages

Starting with Chrome 147, **Chrome blocks WebSocket connections to private network addresses for insecure web pages**.  This is rare but happens occasionally especially when QZ Tray is running on another machine.

#### What's an insecure web page?
* Any website that does NOT use `https://`
* Any website that shows **"Not Secure"** in the address bar<br>
  <img width="558" height="439" alt="image" src="https://github.com/user-attachments/assets/836c5cb2-b49d-42e2-bb98-0d0a7de65a96" />

#### Why would QZ Tray run on another machine?
* QZ Tray is most commonly run on the **same** PC using `https://`, but some environments choose to run QZ Tray in a dedicated (centralized) fashion.  Due to [certificate complexities](print-server#copy-files-to-client), some organizations choose to avoid mixed content restrictions by running the page as **HTTP** instead of `https://`.
* Starting with Chrome 147, Chrome blocks these insecure connections.  QZ Tray will stop working as a result.

#### What can be done?
* **RECOMMENDED**: Well, if your website **CAN** switch to `https://`, Chrome 147 and higher has **FINALLY** [relaxes the mixed content restrictions](https://chromestatus.com/feature/5152728072060928).  This means QZ Tray on another machine will work with `https://`...  but requires a code change before this will work... This is a supported change by the Chrome team.
   ```js
   qz.websocket.connect({ usingSecure: false }); // since 2.0.0
   ```
   * 💡 **NOTE:** To test if this will work for your environment:
      1. Visit https://demo.qz.io
      2. Use the dropdown menu on the <kbd>Connect 🔽</kbd> button (*"Connect to QZ Tray running on a Print Server"*)
      3. Uncheck the <kbd>☐ Secure</kbd> checkbox
      4.  Type in the IP address or hostname of the Print Server
      5. Click <kbd>Connect</kbd><br><img width="331" height="96" alt="image" src="https://github.com/user-attachments/assets/f7d7e42e-c460-4f58-81c2-6a64f87d226d" />
      6. Contact your app developer and ask them to add support for Chrome 147 and higher (link them directly to this article)

   * ⚠️ **WARNING:** This will only work in Chrome 147 or higher (or Edge, Brave, or equivalent).  Older browsers as well as Firefox and Safari may still require the old, insecure page.  See **WORKAROUND** below if you need to support both.
* **WORKAROUND**: If your website CANNOT switch to HTTPS, that's OK... You may continue using QZ Tray by adding your website to the `chrome://flags/#unsafely-treat-insecure-origin-as-secure` exception listing.  This is a workaround and may be lost between browser updates.
   <img width="683" height="436" alt="image" src="https://github.com/user-attachments/assets/75bfc41f-3f8e-4ad5-9dfc-11760251d505" />
  
   * 💡 **NOTE**:Google also offers an [opt-out](https://developer.chrome.com/origintrials/#/view_trial/3826370833404657665), but this temporary option will expire in September 2026.

### iframes

Only for webpages that use iframes, please see [this explainer](https://docs.google.com/document/d/1QQkqehw8umtAgz5z0um7THx-aoU251p705FbIQjDuGs/edit?pli=1&tab=t.0#heading=h.denb9idl4lm0).  If your website does not use iframes, this will not help.

Example:

```html
<iframe src="domainB.example" allow="loopback-network domainB.example domainC.example"></iframe>
```

## Detection

Although it's **technically** possible to detect the state of this permission prompt, it's proven a [challenging task](https://github.com/qzind/tray/issues/1382) and the browsers [haven't been very sympathetic](https://github.com/WICG/local-network-access/issues/69).

Starting with `qz-tray.js@2.3.0`, we will automatically detect and use [`qz-lna.js` module](https://www.npmjs.com/package/qz-lna) if found to help improve the messaging to the user when LNA is the cause of a failed connection.

An example of this integration can be found [here](https://github.com/qzind/tray/blob/6740e69bfc70f94e00f9df71e116e546a44876f2/sample.html#L11-L12).

```html
<!-- LNA Detection -->
<script type="text/javascript" src="js/sample/lna.bundle.min.js"></script>
```


## Corporate Environments
For corporate environments, administrators can bypass these prompts using the `LocalNetworkAccessAllowedForUrls` (or similar) administrative policy to whitelist your specific domain.

1. Enterprise policy for Chrome: https://chromeenterprise.google/intl/en_ca/policies/local-network-access-allowed-for-urls/
1. Enterprise policy for Firefox: https://mozilla.github.io/policy-templates/#localnetworkaccess (WIP, see [here](https://github.com/mozilla/policy-templates/issues/1259))
1. Safari: Unannounced/unknown. Please reachout to your MDM provider.

## Company Branded Installers

Starting with QZ Tray 2.2.6, [Company Branded versions](https://qz.io/docs/company-branded) can influence these through ['policy' provisions](https://qz.io/docs/provisioning#policy), however due to domain-only values, this feature is limited only to Company Branded builds.

> <img height="200" alt="Company Branded Portal" src="https://github.com/user-attachments/assets/ba948eb1-caec-461b-bf54-4e953f7f6714" />


 * 💡 **NOTE**: This feature is available starting with QZ Tray 2.2.6 (April 2026) and all future QZ Tray 2.3.0+ versions.

# Moving Forward

QZ Industries will continue to monitor the WICG for any mechanism to "whitelist" these connections.  Due to initial [pushback from the Chromium](https://github.com/WICG/local-network-access/issues/38#issuecomment-3215671660) team, the prospect of any changes in spec is uncertain.

If you have any questions about this please reach out to support@qz.io.

# A Personal Note

Although this change falls under the WICG umbrella, it's been predominantly spearheaded by one organization: The Google Chrome team.  Although I have found interactions with this team to be professional, I feel very strongly that they've NOT been responsible.  I've provided [use-case for WebSockets](https://github.com/WICG/local-network-access/issues/16) after being asked to as an attempt to explain (and for the WICG to understand) the impact this LNA change makes... but the WICG team has provided hardly any useful mitigation at large.  Dozens of bug reports, hundreds of messages.  By that I mean: Nearly every sane requests to make this rollout developer-friendly has gone dismissed, unanswered, or unresolved and that hurts the very ecosystems that've helped the browser flourish as the gateway to productivity.

Perhaps put best by Chris Edgington [WICG/local-network-access/issues/96(comment)](https://github.com/WICG/local-network-access/issues/96#issuecomment-3863365713):

<blockquote>"A remote server in another country that responds to a CORS preflight is trusted without a prompt. A device 10 feet away on the user's own network that responds to CORS preflight + serves a publicly-trusted cert requires a prompt."</blockquote>

QZ Industries, LLC has a philosophy that no matter how big or small a company is, no what a customer's background or reason to use our product -- They deserve to be heard.  Here at QZ we're a small, two person company -- yet we read and respond to **every single email** and we **always consider the perspective of our customers and end-users**, paid or free.   I feel strongly that the WIGC is knowingly dismissing the perspective of their "customers" here and I'm truly sorry that we couldn't do more to ease this transition for ours.

Thanks for trusting in us and our product and for the understanding during this transition.

-Tres Finocchiaro / Owner / Lead Developer