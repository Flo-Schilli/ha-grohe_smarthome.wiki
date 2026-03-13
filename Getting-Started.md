## Installation

### Step 1: Download the files

#### Option 1: Via HACS
- Make sure you have HACS installed. If you don't, run `curl -sfSL https://hacs.xyz/install | bash -` in Home Assistant.
- Choose Integrations under HACS. Click the '+' button on the bottom of the page, search for 
  "Grohe Smarthome", choose it, and click install in HACS.

At the moment, it is not directly listed in HACS (PR is open) and therefore you have to take additional steps:
1. Open the HACS panel in your Home Assistant frontend.
2. Navigate to the "Integrations" tab.
3. Click the three dots in the top-right corner and select "Custom Repositories."
4. Add a new custom repository:
    - URL: https://github.com/Flo-Schilli/ha-grohe_smarthome
    - Category: Integration
5. Click "Save" and then click "Install" on the Grohe Smarthome integration.
6. Then, restart your HomeAssistant Instance and go to Settings -> Devices & Services -> Add Integration and search for "Grohe Smarthome".
7. Enter your Grohe credentials and click on "Submit".

#### Option 2: Manual
- Clone this repository or download the source code as a zip file and add/merge the `custom_components/` folder with its contents in your configuration directory.

### Step 2: Login

#### Via config flow
The component supports the config flow of home assistant.

After you have added the component and restarted home assistant, you can search for 'Grohe Smarthome':

[[images/search.png|Search for Grohe Smarthome]]

After selecting the component you can enter your credentials (username/password):

[[images/login.png|Enter credentials]]

If everything went well, you get a list of all your found devices, and you can assign them to an area (new or existing):

[[images/found_devices.png|Found devices can be added to areas]]

When you've clicked on finish the devices are added to home assistant and can be managed via UI.

### Step 3: Options
You can change several options in the integration's settings, like setting a custom polling interval.

The polling interval is set to 900s by default, but for some users a polling interval of up to 300s is working.
If you set the polling interval to less than 900s, make sure that you have no other service contacting the Grohe API.
Using the Grohe mobile applications in addition to this integration could also lead to rate-limiting and temporary suspension of your account.
 **Changing the polling interval is at your own risk.**