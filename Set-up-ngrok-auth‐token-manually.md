1. After logging in to ngrok wesbite. Go to https://dashboard.ngrok.com/get-started/your-authtoken and copy the auth-token
2. There are two method to setup ngrok token.
> run command
```
./ngrok authtoken <auth-token>
```
>__NOTE__: You can set auth token using script only. Run `python3 main.py --ngrok_auth_token <auth-token>`