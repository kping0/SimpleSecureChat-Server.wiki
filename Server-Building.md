# Server Building

## Dependencies

     OpenSSL with development files
     MYSQL/MariaDB with development files

Getting these dependencies varies across distributions.

### Debian

    sudo apt-get install mariadb-server libmariadb-dev default-libmysqlclient-dev libssl-dev gcc make build-essential

### Fedora
    
    sudo yum groupinstall "Development Tools"
    sudo yum install mariadb-server mariadb-common mariadb-config mariadb-devel mariadb-libs mariadb-server-utils openssl-libs gcc make 
    
## Building
    
To build the server, run

    ./configure && make && sudo make install 


