# Git Clone
先前往 https://git-scm.com/downloads 下載`Git`並進行安裝  
安裝完後再打開`Visual Studio Code`把終端機拉出來  
拉出來後再點`+`號把`bash`打開  
  
打開後再用`ssh-keygen`來生成鑰匙  
生成完後再用`cat [檔案位址]`來抓取公鑰  
抓到後再前往 [Settings](https://github.com/settings/keys) 去新建鑰匙, 然後貼上剛剛抓到的公鑰  
貼好後再前往自己開的專案, 然後點擊`Code`頁面下的綠色`Code`按鈕, 把SSH的連結複製下來  
  
複製完後再返回剛才的終端機, 並輸入`git clone [剛剛複製的連結]`把專案複製到自己的電腦  
最後, 就可以開始對該專案進行編輯了

# Git Push
### 先前往跟之前一樣的終端機, 然後輸入以下指令:
* `git config --global user.email [你的信箱]`
* `git config --global user.name [你的名稱]`

### 輸入完後, 再依序輸入以下指令:
* `cd [專案資料夾]`
* `git add -A`
* `git commit -m [註解]`
* `git push origin master`

最後, 就可以回到github介面做確認了

# Git Pull
### 如果要從本地端同步資料, 只需輸入以下指令:
* `cd [專案資料夾]`
* `git pull origin master`

然後, 就可以繼續github上面的進度了