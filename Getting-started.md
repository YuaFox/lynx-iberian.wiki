## Requirements
- [ ] Debian/Ubuntu server or similar
- [ ] Git installed
- [ ] Docker installed

## Get Lynx-Iberian

Run the following command to get the initial project

```bash
git clone https://github.com/YuaFox/lynx-iberian-example.git && cd lynx-iberian-example
```

## Start Lynx-Iberian

This command will execute a Lynx-Iberian instance and a database. It can take a while the first time you run it.

```bash
docker compose up
```
When you see a text like this `Lynx-Iberian is up and running!` you should see something in this url: http://localhost:8080

The default credentials are:

Username: lynx  
Password: lynx

## Adding pictures!

Stop Lynx-Iberian pressing Ctrl+C

Probably you will need to give yourself permissions to edit the bot files, run the following command:
```bash
sudo chown -R $USER config
```

Then, inside the `config/local/default` folder put your images, videos etc...

![Screenshot from 2023-04-30 19-12-28](https://user-images.githubusercontent.com/30082001/235366725-10c18420-81e3-42e8-bbc4-265c4e1304cc.png)

## Adding a social media: Twitter

Go to your project in https://developers.twitter.com

Make sure to have authentication set up with Write access!

![Screenshot from 2023-04-30 19-16-09](https://user-images.githubusercontent.com/30082001/235366915-c7f51757-5ede-496f-9ca3-bda3f0acf42b.png)

![Screenshot from 2023-04-30 19-18-42](https://user-images.githubusercontent.com/30082001/235366985-7716df24-f6d8-4419-b410-b1a4383c80ea.png)

After these steps you should have 4 keys:

From step 2: api key and api secret  
From step 3: access token and access secret

Edit the `docker-compose.yml` file

Uncomment the twitter lines
```
TWITTER_API_KEY: "paste your api key here"
TWITTER_API_SECRET: "paste your api secret here"
TWITTER_CLIENT_ID: "paste here your access token"
TWITTER_CLIENT_SECRET: "paste here your access secret"
```

## Testing the setup

Start Lynx-Iberian again with
```bash
docker compose up
```

If you did it correctly you should see Twitter enabled in publishers

![image](https://user-images.githubusercontent.com/30082001/235367186-62b70438-a016-4a80-b2ed-6ecf0b41e487.png)

Click publish and you should see your image on Twitter.

![image](https://user-images.githubusercontent.com/30082001/235367245-c85e9c65-59f6-4864-af9d-57abb3c0f7f5.png)

By default the bot publishes every hour. To run the bot in background mode start Lynx-Iberian with 
```bash
docker compose up -d
```

