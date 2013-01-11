I want to overwrite some settings in boss.config with development settings. The code below can be used to have an additional 'boss_development.config' and 'boss_production.config' in which you can overwrite the basic settings from 'boss.config'.

First it looks for boss_env in the operating system environment if not found it will fallback to the boss_env environment.

Warning: I'm not sure which boss configuration environment parameters can be overwritten. I use it to overwrite my application specific environment parameters.

`
-module(app_00_config).
-export([init/0]).
-define(CONFIG_BASENAME, "boss").

init() ->
	ConfigFile = ?CONFIG_BASENAME ++ "_" ++ env() ++ ".config",
	case file:consult(ConfigFile) of
		{ok, [Config]}  -> config(Config);
		{error, enoent} -> ok			% no configuration overrides present
	end.

env() ->
	case os:getenv("boss_env") of
		false -> atom_to_list(boss_env:boss_env());
		Env   -> Env
	end.

config(Config) ->
	true = lists:all(fun app_config/1, Config),
	ok.

app_config({App, Config}) ->
	lists:all(fun({Par, Val}) -> app_config_set_env(App, Par, Val) end, Config).

app_config_set_env(App, Par, Val) ->
	application:set_env(App, Par, Val),
	true.
`