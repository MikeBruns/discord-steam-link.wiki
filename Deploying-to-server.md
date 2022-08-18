# Deployment to server steps
1. ssh into server
2. Clone repo to directory of your choice
3. `npm i`
4. `npm run dotenv:login` if you haven't logged in to dotenv account on https://ui.dotenv.org/
5. `npm run dotenv:pull` pulls dotenv properties down and creates necessary files
4. `npm run prod:start` will start the bot with pm2 to start long running application