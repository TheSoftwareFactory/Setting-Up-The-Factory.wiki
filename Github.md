## Setting up credentials

You can create a personal access token either on [Github site](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) or using Jenkins. Remember to give the token repo rights and admin rights for repo_hook and org_hook.  Go to _Manage Jenkins_ → _Configure System_ → _Github_.

In _Credentials_, click add. In _Kind_, choose _Secret text_ and enter the access token in the secret-field. After you're done, click _Test connection_ to check that it works. 

If the Jenkins is run behind a firewall, a [Webhook](https://github.com/TheSoftwareFactory/Setting-Up-The-Factory/wiki/Webhooks) must be used. In _Override Hook URL_-setting, specify the URL of the forwarding service and add `/github-webhook/` to the URL. In _Shared secret_, select the token created in previous step.

<kuva>