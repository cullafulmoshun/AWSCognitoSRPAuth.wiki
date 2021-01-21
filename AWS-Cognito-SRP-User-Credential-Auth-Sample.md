Welcome to the AWSCognitoSRPAuth wiki!

This repo is a sample that works for my scenario for a server side client to be able to authenticate against an API resource secured by AWS Cognito OAuth based Federation.

This sample is a C# .NET Core console application that will read the required settings from an appsettings.json file and authenticate against the AWS IDP using a user credential style code flow to get an Access Token and ID Token.  One catch that foiled my initial attempts to get this authentication working was that I needed to use the IdToken as the Bearer token in my API requests, rather than Access Token as would normally be the case in most OAuth scenarioes.

