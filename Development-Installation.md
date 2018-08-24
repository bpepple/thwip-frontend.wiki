#### Thwip backend ####
1. If you haven't already installed the Thwip backend go do that first: [Thwip installation instructions](https://github.com/bpepple/thwip/wiki/Installation-on-Fedora-Linux)

#### Thwip Frontend (for development) ####
1. Install npm if you don't have it already: `sudo dnf install npm`
2. Clone the Thwip frontend: `git clone git@github.com:bpepple/thwip-frontend.git`
3. Change to the directory where you cloned the repo: `cd thwip-frontend/`
4. Install the project dependencies: `npm install`
5. Create an environmental file named .env.development.local with the following information (**Note**: If the Thwip backend is at a different ip address or port, change it): `REACT_APP_API_URL=http://127.0.0.1:8000`
6. Make sure the Thwip backend is up and running, and then run: `npm start`
7. Hack away on the code all you want. :smiley:  