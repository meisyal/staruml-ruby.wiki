Before you can use Ruby extension for StarUML 2, you already have StarUML 2 installed on your computer. StarUML 2 can be downloaded from [this page](http://staruml.io/download).

## Install Ruby extension

There are several ways to get this extension for StarUML 2; through StarUML extension repository, from URL or manual. Note that internet connection is needed to perform the installation.

### StarUML extension repository

This installation method is explained as follows:

1. Click **Tools** -> **Extension Manager...** on menu bar of StarUML. The Extension Manager window will appear as a pop-up window.
2. Select **Registry** button.
3. Type `ruby` on search box. Ruby extension will appear.
4. Press **Install** button of Ruby extension.

I **highly recommend** this installation method because it's going to install the stable version of the extension. Beside that, the installed extension is from StarUML extension repository. It means the extension is officially registered.

### From URL

Follow these steps below:

1. Click **Tools** -> **Extension Manager...** on menu bar of StarUML. The Extension Manager window will appear.
2. Select **Install From URL...** button in the bottom left corner of the pop window.
3. Enter the following URL `https://github.com/meisyal/staruml-ruby`.
4. Press **Install** button.

### Manual

If you prefer to install the extension manually, follow these steps below:

1. Download the latest package of staruml-ruby [here](https://github.com/meisyal/staruml-ruby/releases).
2. Create a new folder `meisyal.starumlruby` in this location. Location depends on your operating system.
   - Linux: `~/.config/StarUML/extensions/user`
   - macOS: `~/Library/Application Support/StarUML/extensions/user`
   - Windows: `C:\Users\<user>\AppData\Roaming\StarUML\extensions\user`
3. Extract the package to new extension folder.
4. Open or restart StarUML if you have already opened it.

## Verify installation

To verify the Ruby extension is installed on StarUML 2, open the StarUML extension manager again (**Tools** -> **Extension Manager...**) and then click **Installed** tab. The installed extension will be displayed as a list. If the Ruby extension appears on that list, it means this extension is successfully installed.

That's it!