### Các bước chuẩn bị cần thiết cho new website của user
1. call setup webhook trên gogs cho repository vừa tạo của user
![image](https://cloud.githubusercontent.com/assets/1621069/22136384/d28e7844-df06-11e6-8dc3-2b71b66c9def.png)
2. tạo new project tren github cho user lấy repo url có user, pass
3. add config cho repository này trong git-hook-listener 
![image](https://cloud.githubusercontent.com/assets/1621069/22136494/7df8748c-df07-11e6-8b4b-9a26c239d231.png)

### Overview flow
```
EasyApp               Gogs(private git server)              Git-hook-listener                               Github
build and depoly   -> 
                      private repo got update
                      follow repo's webhook config  ->  
                                                        got POST (push event info) from gogs
                                                        clone or pull update from gogs repos  
                                                        follow config ('then' section) push data github
                                                                                                   ->   
                                                                                     received update data in gh-pages branch
                                                                                         github gh-page site updated 
```

### Config
#### config nginx
* Tạo virtual host git-hook-listener.easywebhub.com -> port của git-hook-listener app
```
{
    listen 80;

    server_name git-hook-listener.easywebhub.com;

    location / {
        proxy_pass http://127.0.0.1:8001; // port theo port dang config trong git-hook-listener
    }
}
```
#### gogs
* Create webhook setting
```
url: 'https://git-hook-listener.easywebhub.com/web-hook' 
secret: match secret in git-hook-listener config
```

#### git-hook-listener config
* hiện tại git-hook-listener se ignore tất cả command result error trong 'then' section và thực hiện command tiep theo
```
{
            "repoUrl": "http://qq:d65f1c188efa497d2e9d28f1ea83b42625b574b1ec7e98b02db1404a9882faf2@source.easywebhub.com/qq/test-pull.git", // gogs repo http url with username and password
            "branch": "gh-pages", // branch in push event send from gogs, use for matching gogs's event -> config
            "cloneBranch": "gh-pages", // branch git-hook-listener will clone (only affect first time clone) cac request sau la pull, cloneBranch không có tác dụng
            "path": "repositories/test-pull",
            "args": [],
            "then": [
	        // this command will only work first time, if change url use set-url command
                {
                    "command": "git",
                    "args": [
                        "remote", "add", "github", "https://thayUserNameVoDay:thayPassVoDay@github.com/nemesisqp/test-pull-dst.git"
                    ],
                    "options": {env: process.env, cwd: "repositories/test-pull"}
                },
                // push to gh-pages github remote
                {
                    "command": "git",
                    "args": [
                        "push", "--force", "github", "gh-pages"
                    ],
                    "options": {env: process.env, cwd: "repositories/test-pull"}
                }
            ]
        }
```
