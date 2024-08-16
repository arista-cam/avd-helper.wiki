## AVD Documentation
As part of AVD's `eos_cli_config_gen` role, it will generate a series of markdown files that document the deployed topology. <br>
This files are located in the `./topologies/{SELECTED TOPOLOGY}/documentation` folder.

## Document Hosting Container
In order to provide a simpler way to access the documentation, AVD-Helper will stand up a [miniserve](https://github.com/svenstaro/miniserve) docker container and will automatically host the documentation folder.

## Accessing the Documentation
Simply select `3. Open Topology Documentation` from the Main Menu. <br>
AVD-Helper will create the miniserver container and then provide access information once operational. <br>
The documents will be accessible from http://{CLAB_HOST_IP}:8080

