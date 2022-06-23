#### [ Notes ](#Notes)

## Notes
- current Hand-on-lab will be base on the articles 
  - [Host ASP.NET Core on Linux with Nginx](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-6.0)
  - [Advanced example: Use configs with a Nginx service](https://docs.docker.com/engine/swarm/configs/#advanced-example-use-configs-with-a-nginx-service)
  - [resolver](http://nginx.org/en/docs/http/ngx_http_core_module.html#resolver)
- we are going to 
  - create three WebApi app 
    - with only http connection (https will be disabled)
    - have Bearer token protection
  - configure Nginx
    - only with ssl enabled
    - which redirects an **HTTPS** requests to an **HTTP**-only WebApi applications
      - it means Nginx will work as a reverse proxy
    - which works as a load balancer for WebApi applications
