## How web request handling works
[src/boss_web_controller.erl](https://github.com/evanmiller/ChicagoBoss/blob/master/src/boss/boss_web_controller.erl) is responsible for starting web servers and handling all web requests. 

During init(Config) function execution, configuration information is loaded from the boss.config file of the directory where ./init-dev.sh or ./init.sh was started, using boss_env:get_env(option_name, default_value) function.

handle_request(Req, RequestMod, ResponseMod) function is executed with Req from the webserver, and the RequestMod and ResponseMod are the server specific atoms for simple_bridge to create simple_bridge request and response wrappers. Simple_bridge wrappers allow to have the same API for handling web server requests and responses without worrying if the web server is Inets, Yaws, Mochiweb, Cowboy or Misultin.

handle_request(Req, RequestMod, ResponseMod) function takes the URL of the request and matches it against the list of base_url tuples of all CB applications in boss.config, if the URL matches the base URL, the function decides if it needs to server static content file or it executes process_request/5 function.

## How BossMQ works
CB has a pluggable message que architecture. By default, [bmq](https://github.com/evanmiller/ChicagoBoss/tree/master/src/bmq) is used, however any MQ software can be used if the adapter is written to follow the same API as [boss_mq_adapter_bmq.erl](https://github.com/evanmiller/ChicagoBoss/blob/master/src/boss/mq_adapters/boss_mq_adapter_bmq.erl)

boss_web_controller:init/1 starts BossMQ by calling boss_mq:start() and boss_mq module starts boss_mq_sup supervisor that supervises boss_mq worker process, which are gen_servers and their behaviour implementation is in [boss_mq_controller.erl](https://github.com/evanmiller/ChicagoBoss/blob/master/src/boss/boss_mq_controller.erl)

TODO: deep dive into bmq, how mbq and channels supervision trees work.