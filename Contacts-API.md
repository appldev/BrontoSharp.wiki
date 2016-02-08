## Overview

The Contacts API gives access to CRUD operations on your Bronto Contacts. It also allows you to manage your custom contact fields, and provides extension methods that makes field management easier.

### Usage
```C#
Bronto.API.LoginSession login = Bronto.API.LoginSession.Create(apiToken);
Bronto.API.Contacts contactsApi = new Bronto.API.Contacts(login);
```

### Create operations
Creating contacts is easy. You can create one or more contacts in one transaction using the ``Add()`` method.

#### Example
````C#
BrontoService.contactObject contact = new BrontoService.contactObject()
{
    email = "mra@applications.dk",
    status = Bronto.API.ContactStatus.Onboarding
};

Bronto.API.BrontoResult result = contactsApi.Add(contact);
if (result.HasErrors)
{
    result.ErrorIndicies.ToList().ForEach(id =>
    {
        Console.WriteLine("Error code {0}: {1}", result.Items[id].ErrorCode, result.Items[id].ErrorString);
    });
}
else
{
    Console.WriteLine("A contact with the Id '{0}' was created", result.Items.First().Id);
}

````


