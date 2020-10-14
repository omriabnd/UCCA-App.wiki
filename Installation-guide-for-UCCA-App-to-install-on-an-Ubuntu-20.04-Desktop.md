Courtesy of Sriram (sriramchaudhury@gmail.com)

# Installation guide for ucca-app to install in ubuntu-20.04 desktop


1. add path /usr/bin to PATH in the beginning so that it takes /usr/bin/curl for curl command instead of from anaconda envrironment

	which curl should point to /usr/bin/curl


2. Install nvm

	wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.36.0/install.sh | bash
	Close and reopen your terminal to start using nvm 

3. Install nodejs version 8.17 (later versions will not work)

	nvm install v8.17.0

	check the node version

	node --version
	v8.17.0


4. Install yarn

	remove the yarn other package by default installed in ubuntu

	sudo apt remove yarn

	curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
	echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

	sudo apt update && sudo apt install --no-install-recommends yarn

	Go to 'Client' directory inside ucca-app and run 'yarn install'
	It should end with out any error.

	cd Client
	yarn install

5. Install gulp

	Inside 'Client' directory run the following commands.

	cd Client

	npm install --global gulp-cli

	npm install --save-dev gulp

	check with  gulp -v

6. Change the port in gulp/server.js

	In line 36 in change gulp/server.js (change port 8000 to 8085)

	server.middleware = proxyMiddleware('/api', {target: 'http://localhost:8085', changeOrigin: true});

7. Run the Frontend


	Run the following command inside 'deployment' directory

	cd deployment
	sudo docker-compose up

	Go to the client directory and run the following command.

	cd ../Client
	gulp serve

	It will open the frontend in the browser , you can login with the admin credential

	user: admin.ucca2@cs.huji.ac.il password: adminucca