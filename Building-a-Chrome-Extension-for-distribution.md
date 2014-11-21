In order to distribute a production build of the Chrome extension for testing you need the following steps:

1. Build the extension with a fake extension id (here we use `FOOBAR`). You only need to do this the first time. After this step you'll have a certificate to rebuild the extension with the same ID each time.

        $ ./env/bin/hypothesis extension production.ini chrome \
          https://hypothes.is chrome-extension://FOOBAR/public
2. Now go to `chrome://extensions` and ensuring you have "Developer mode" enabled select the "Pack extension..." option. Choose the "Extension root directory" but leave the "Private Key" input empty and click "Pack Extension".
3. This will generate `chrome.crx` and `chrome.pem` files in the chosen directory. Drag the `chrome.crx` file onto the extensions window and install it. Once installed make a note of the id, you'll be using this for all future builds.
4. Regenerate the production Chrome extension using the new extension id.  

        $ ./env/bin/hypothesis extension production.ini chrome \
          https://hypothes.is chrome-extension://{NEW_ID}/public
5. Return to the Chrome extension settings window and repeat Step 2 this time providing the `chrome.pem` as the "Private key file". A new `chrome.crx` will be generated.

To install the `crx` file the user will need to drop it into the `chrome://extensions` window.
To update the extension just repeat steps 4 & 5 using the same certificate each time.