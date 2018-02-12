```less
nano server.cpp
```

```c++
#include <sys/socket.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <string.h>
#include <iostream>
#include <stdlib.h>

using namespace std;

int main(int argc, char *argv[])
{
        if(argc!=3)
        {
                cout<<"usage: ./server ip port";
                exit(1);
        }

        int socket_fp=-1;

        struct sockaddr_in server_address,client_address;
        char buff[1024];

        socket_fp=socket(AF_INET,SOCK_DGRAM,IPPROTO_UDP);

        memset(&server_address,0,sizeof(server_address));
        memset(&client_address,0,sizeof(client_address));

        server_address.sin_family=AF_INET;
        server_address.sin_addr.s_addr=inet_addr(argv[1]);
        server_address.sin_port=htons(atoi(argv[2]));

        int client_addressLen=sizeof(struct sockaddr_in);

        bind(socket_fp,(struct sockaddr*)&server_address,sizeof(server_address));

        while(1)
        {
         recvfrom(socket_fp,buff,1024,0,(struct sockaddr*)&client_address,(socklen_t*)&client_addressLen);
         cout<<buff<<endl;
        }

        close(socket_fp);

        return 0;
}
```
### compile & use
```bash
g++ -o server server.cpp
./server 
```