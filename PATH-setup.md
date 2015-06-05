## What is the PATH environment variable ##
The environment variable PATH determines the order of the folders inspected by the operating system to find the commands to be used.

In the Windows family of Operating Systems, each entry is separated by a semi-colon, `;`.

(On the Unix side the separator is the colon character, `:`.)

## Edit the value of PATH ##

1. <a name="findeditenv"></a>On our Windows machine, click on the [`Start`](images/Start.png) and in the Search text box type

	Edit environment

   You will get something like the following:

   ![Find Edit environment varialble](images/LookForEditEnvironmentVariable.png)

1. <a name="editenv"></a>Click on `Edit environment variables for your account` and you will be presented with a panel with a list of environment variables for you account (top) and for the system (bottom).

   ![Environment varialble](images/PATH.png)

   You have only the rights to change the values for the variables in your account.

1. Find and select the `PATH` environment variable, then click the `Edit` button:

![Edit PATH environment varialble](images/EditPATH.png)

Now you can add for example `C:\opt\bin;` at the beginning of the value.