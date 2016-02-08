## Overview

Using the Login API is mandatory to using the other API Services. With the Login API you create the LoginSession class, which is used in the constructor of all other API service classes.

### Usage

````C#
// 1. Add your API token below (go to Home > Settings > Data Exchange in Bronto to see your API Key
string apiToken = "<my API key>";

// 2. Create your login session by logging in
Bronto.API.LoginSession login = Bronto.API.LoginSession.Create(apiToken);
````