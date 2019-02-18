    tasks.[tNNN|all].logging.loglevel = [trace|debug|info|warn|error|fatal]
    tasks.[tNNN|all].task = [edit|delete|start|shutdown|suspend|resume]
    tasks.[tNNN|all].flags.[failIf,create,update] = [flags which are valid for complett task. rewriteable in resource config]
    tasks.[tNNN|all].flags.failIf.[exists|notExists|started|stopped] = [true|false]
    tasks.[tNNN|all].flags.[create|update] = [true|false]
    ...
    tasks.[tNNN|all].domain.name = [weblogic domain name]
    tasks.[tNNN|all].domain.login.url = [url of adminserver of weblogic domain]
    tasks.[tNNN|all].domain.login.username = [username of login to adminserver]
    tasks.[tNNN|all].domain.login.password = [password of login to adminserver]
    tasks.[tNNN|all].domain.[servers|clusters|datasources|applications|libraries|...].[rNNN|all].flags.[failIf,create,update] = [flags which are valid for resources. these are exactly the same as in 'task.flags' rewriteable in resource config]
    

