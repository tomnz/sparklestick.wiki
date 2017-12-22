_For anyone working through this guide: If something in the process didn't work quite as you expected, or you encounter an issue you think others should know about, please update this page!_

[resin.io](https://resin.io) is a platform that allows you to easily deploy [Docker containers](https://www.docker.com/what-container) to IoT devices such as the Raspberry Pi. In a nutshell, you install resin.io's "supervisor" software onto the Raspberry Pi. The supervisor then takes care of connecting to the internet, and regularly checking to see if it should install any containers. By using it to deploy sparklestick, you gain the following benefits:

- View the status of each sparklestick device in resin.io's dashboard.
- Absolutely zero configuration (e.g. SSH, installing dependencies, etc) on the actual Pi is required. By pushing a Docker container, the entire runtime environment is already present, and guaranteed to work in a reproducible way. The only setup is burning the resin.io image to the SD card.
- Can potentially deploy to many devices at once! Create a whole fleet of sparklesticks if you want!

Deployment is simple, but there is some initial setup. Follow the steps in resin.io's [Getting Started guide](https://docs.resin.io/raspberrypi/go/getting-started/) - but instead of cloning their sample project, clone sparklestick instead (`git clone https://github.com/tomnz/sparklestick.git`).

After completing this guide, you should be good to go! The software will be deployed to your device. Any time you want to upgrade, just `git push resin master`!