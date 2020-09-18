# 각 호스트별 ssh key를 설정하는 법
### ~/.ssh/config 추가 (644 mode)
    Host github.com
       HostName       github.com
       IdentityFile   ~/.ssh/everjs_id_rsa
       IdentitiesOnly yes
