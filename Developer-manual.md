# Intro to manual
Reactalk was design to be a prototype with only the basic commands required for a developer to develop React web applications using CRA. As such, there are still many features that are in development and we will look into implementing and improving these in the future. 

For developing new features or adding changes, refer to the following sections below for more information on development and testing.

> IMPORTANT:
> These instructions assume the project has been setup according to the Setup and run Reactalk for development section in the README.md.

# Contents page
* [Developing and testing with Google Speech API service enabled](https://github.com/alyu201/Reactalk/wiki/Developer-manual/_edit#developing-and-testing-with-google-speech-api-service-enabled)
* [Developing and testing with Google Speech API service disabled](https://github.com/alyu201/Reactalk/wiki/Developer-manual/_edit#developing-and-testing-with-google-speech-api-service-disabled)


# Developing and testing with Google Speech API service enabled
## Step 1: Reactalk codebase
Open the Reactalk extension codebase or repository, and ensure that you are in the root directory.

<img width="449" alt="image" src="https://user-images.githubusercontent.com/90686755/196587857-016b7721-ef42-42e5-95dc-dfe8794a93bc.png">

> (Note: If you can see ‘node_modules’ within the first folder level as shown in the File explorer in the screenshot, then you have set it up correctly).

## Step 2: Build and run Reactalk
To build and run the Reactalk extension, press F5.
(Note if it doesn’t work, press F5 again and this warning should appear)


<img width="214" alt="image" src="https://user-images.githubusercontent.com/90686755/196587939-172a8338-af18-4cc0-aa85-a1d8e7cc7836.png">

Click ‘Cancel’ and press F5 again. 

**The main idea is that a separate VSCode window should appear as shown below (Extension Development Host window):**

<img width="452" alt="image" src="https://user-images.githubusercontent.com/90686755/196587962-1da18322-5f3d-475c-b184-c21236c69376.png">

## Step 3: Open VSCode Command Palette
In the new popup window, press:
* Windows: `ctrl + shift + p`
or
* Mac: `cmd + shift + p`

This should open up the Command Palette of VSCode.

## Step 4: Execute the Start Reactalk command
An options list of commands should appear. Please choose the **Start Reactalk** option.

<img width="356" alt="image" src="https://user-images.githubusercontent.com/90686755/196588139-a34f98c8-1bbe-4ed6-9cee-198161309214.png">

## Step 5: Start speaking
The extension has now started and you may begin using Reactalk. To start speaking, click the **Start Reactalk** button.

<img width="304" alt="image" src="https://user-images.githubusercontent.com/90686755/196588202-e8a496dc-a9a9-40d8-919b-2f25c22741ae.png">

<img width="244" alt="image" src="https://user-images.githubusercontent.com/90686755/196588210-742a7b83-93c9-46c5-bd9b-51cce79351cd.png">

## Step 6: Close dev environment
To close the dev environment, simply close the popup Extension Development Host window. Or by clicking the terminate button (red square button) in this panel.

<img width="179" alt="image" src="https://user-images.githubusercontent.com/90686755/196588265-2b953ad7-636c-4e2d-af5e-631dea927e07.png">

***

# Developing and testing with Google Speech API service disabled
## Step 1: Reactalk codebase
Open the Reactalk extension codebase or repository, and ensure that you are in the root directory.

<img width="449" alt="image" src="https://user-images.githubusercontent.com/90686755/196588711-39691b97-6c67-41e6-b0d4-87d9b2fa6a44.png">

> (Note: If you can see ‘node_modules’ within the first folder level as shown in the File explorer in the screenshot, then you have set it up correctly)

## Step 2: extension.ts
Navigate to and open src/extension.ts. In `extension.ts`, go to line 43 and change the string input to the `processCommand()` method to the input command to test. For example, to test the `add element container` command, change line 43 to `processCommand(“add element container”)` as shown below.

<img width="452" alt="image" src="https://user-images.githubusercontent.com/90686755/196588871-a64fee28-81fd-479c-ac3c-f0af3ee545fc.png">

## Step 3: Build and run Reactalk
To build and run the Reactalk extension, press F5.
(Note if it doesn’t work, press F5 again and this warning should appear)

<img width="214" alt="image" src="https://user-images.githubusercontent.com/90686755/196588923-b0dbab3d-3606-43c3-9eb9-189adb7887ab.png">

Click ‘Cancel’ and press F5 again. 

**The main idea is that a separate VSCode window should appear as shown below (Extension Development Host window):**

<img width="452" alt="image" src="https://user-images.githubusercontent.com/90686755/196589022-571f3e32-0917-4c29-89bd-989d34e4feb2.png">

## Step 4: Setup test file
Ensure you have a corresponding file created and opened with a suitable filetype (.js or .html) in the Extension Development Host window for the command in test to execute in.

<img width="452" alt="image" src="https://user-images.githubusercontent.com/90686755/196589096-8232cdd8-3a2f-46dc-91cf-5cb6b2d811de.png">

## Step 5: Open VSCode command palette
In the new popup window, press:
* Windows: `ctrl + shift + p`
or
* Mac: `cmd + shift + p`

This should open up the Command Palette of VSCode.

## Step 6: Execute the Process Command command
An options list of commands should appear. Please choose the **Process Command** option.

<img width="393" alt="image" src="https://user-images.githubusercontent.com/90686755/196589187-f22a7982-c21c-4279-b06c-8fc6a5adcc4c.png">


## Step 7: Command execution results
You should now see the results given by executing the command. In this example, the `add element container` command was executed.

<img width="452" alt="image" src="https://user-images.githubusercontent.com/90686755/196589262-e403c43e-a842-49bb-917f-d1eea6703a58.png">


An info dialogue popup will also be shown at the bottom right corner of VSCode with the message ‘Processed’ if the command executed successfully.

<img width="323" alt="image" src="https://user-images.githubusercontent.com/90686755/196589287-42d98977-d8f3-40da-b698-1777d41835ab.png">

If an error occurred with executing the command at test, an error message will be displayed.

<img width="422" alt="image" src="https://user-images.githubusercontent.com/90686755/196589312-b1a53c98-2f43-404c-aeff-b97614352a25.png">

Along with an error message in the bottom right corner popup.

<img width="330" alt="image" src="https://user-images.githubusercontent.com/90686755/196589360-47fef54b-e63a-4f4b-904b-c68afc37055f.png">


## Step 8: Close dev environment
To close the dev environment, simply close the popup Extension Development Host window. Or by clicking the terminate button (red square button) in this panel.

<img width="179" alt="image" src="https://user-images.githubusercontent.com/90686755/196589395-df1c15f9-3f65-4394-95f5-8582347cd369.png">
