## FAQ

------

#### Question:
**Why I cannot authenticate with a PAT into Azure DevOps - Error message is "401: unauthorized"**

#### Answer:
Probably you have created a PAT for a specific organization. Make sure when you create a PAT in Azure DevOps to select "All accessible organizations" in the "Organization" dropdown.

![img.png](FAQ_images/all_organizations.png)

Also, please vote for the following [ticket](https://developercommunity.visualstudio.com/t/Profiles-REST-does-not-work-with-PAT-for/10384195) opened to the Azure DevOps team; hopefully, they will fix their issue on this.

------

#### Question:
Does the plugin support Azure DevOps Server?

#### Answer:
Currently, the plugin supports only Azure DevOps Service. Azure DevOps Server support is planned for the future.

------

#### Question:
Does the plugin support Azure DevOps Pipeline syntax with highlighting and auto-completion?

#### Answer:
Currently, the plugin does not support Azure DevOps Pipeline syntax highlighting and auto-completion. This feature is planned for the future.

------

#### Question:
**How to create a PAT in Azure DevOps?**

#### Answer:
Follow Azure DevOps documentation [here](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=Windows).

------

#### Question:
**How to report a bug in the plugin?**

#### Answer:
You can open a bug in the following [GitHub repository](https://github.com/edgafner/dorkag/issues). You can also do it directly from the IDE when an error occurs by clicking on the "Report" button.
![img_1.png](FAQ_images/report_from_ide.png)

------

#### Question:
Why is the plugin not available in the JetBrains plugin marketplace?

#### Answer:
The plugin is available for a range of IDE versions - check your IDE version and make sure it is supported by the plugin. If your IDE version is supported, try restarting your IDE and check again. If the plugin is still not available, please open a bug, and we will try to help.

------

#### Question:
Why is the plugin not free? And why is it so expensive?

#### Answer:
We would love to make the plugin free, but since we are spending a lot of time developing and maintaining the plugin, we need to charge for it until Microsoft, JetBrains, or any other organization sponsors us to continue developing and maintaining the plugin.

In case you cannot afford the plugin, please contact us at jgafner@dorkag.com, and we will try to help.

------

## Known Issues
* Cover all timeline events - we know that we currently miss some timeline events, so not all the Azure DevOps events are available in the plugin. We plan to cover all events in future releases.
* Azure DevOps Server support - currently, the plugin supports only Azure DevOps Service. Azure DevOps Server support is planned for the future.
* Azure DevOps Pipeline syntax highlighting and auto-completion - currently, the plugin does not support Azure DevOps Pipeline syntax highlighting and auto-completion. This feature is planned for the future.
* Azure DevOps Security Group and Team - currently, we do not fully support Azure DevOps Security Group and Team. We plan to support it in future releases.
* Azure DevOps Work Item - currently, there is no support for Azure DevOps Work Item. We plan to support it in future releases.
* OAuth2 authentication flow - currently, the plugin supports only PAT authentication. OAuth2 authentication flow is planned for the future.
