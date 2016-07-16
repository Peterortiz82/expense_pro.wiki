### Activate per user
`Feature.activate_user(:feature_name, @user)`

### Deactivate per user
`Feature.deactivate_user(:feature_name, @user)`

### Activate for all users
`Feature.activate(:feature_name)`

### Deactivate A Feature
`Feature.deactivate(:feature_name)`

---

Name | Description | Available to Some | Available to All
------------- | ------------- | ------------- | ------------- | -------------
:search | search expenses | false | false
:invite_user | invite users to an expense list | false | false
