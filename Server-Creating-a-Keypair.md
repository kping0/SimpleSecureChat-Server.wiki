# Server Keypair Generation
### Dependencies
You need the openssl binary. This can be installed by running

    sudo apt-get install openssl
    sudo dnf install openssl

### Generating the Keypair
To generate the keypair run

    openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem

### Modifing the settings
After generating the key you need either put the keyfiles in '~/.sscs_conf/' named 'cert.pem & key.pem' by default OR put them in an absolute location and change the config via 

     ssc_server_config str SSCS_CERTFILE your_path_to_cert.pem
     ssc_server_config str SSCS_KEYFILE your_path_to_key.pem

### Distribution to clients
Your clients (people using your server) need to have the public keyfile (in this case cert.pem) in their '~/.ssc_conf/' folder under the name 'cert.pem' OR have it in an absolute location and have them change their client configuration via 

    ssc_client_config str HOST_CERT your_path_to_cert.pem