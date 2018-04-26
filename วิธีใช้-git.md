1. ที่ cmd ต้องรัน คำสั่งด้านล่างได้ 
> git --version
2. ดูว่าตอนนี้ git มันมี config เป็นไงมั่ง 
> git config --list
3. ถ้าเราไปสร้าง repo ไว้ตาม host เช่น github, gitlab ไว้แล้ว มันก็จะมี repository ให้ประมาณนี้ https://gitlab.com/[your name]/[your project name].git ให้ใช้คำสั่งต่อไปนี้ เพื่อเริ่มเขียน code 
> git clone https://[your username]@gitlab.com/[yourname]/[your projectname].git
4. หลังจาก ข้อ 3. ก็ควรจะได้ folder เกิดขึ้นใน path ปัจจุบันที่เราเล่นอยู่ ก็ให้ cd [folder] เข้าไปข้างในแล้วใช้คำสั่ง
> git pull
5. ลองแก้ file อะไรสักหน่อย เช่น README.md แล้วใช้คำสั่ง
> git diff
6. ถึงแม้ว่าเราจะแก้ทีละหลายๆ ไฟล์ แต่เราสามารถแยกว่าจะ commit file ไหนบ้าง มี file ไหนบ้างก็ addๆ เข้าไป เสร็จแล้วใช้คำสั่ง git status มันจะแยกแยะให้ว่าอะไรแก้บ้าง และจะ commit file ไหนบ้าง ด้วยคำสั่ง
> git add [filename]
7. รันคำสั่งรัวๆ 12 123 12 12 1 เฮ้ย ไม่ใช่
> git commit -m "Commit message"<br/>
> git push origin master
8. มันจะมี file/folder ที่ไม่ต้อง commit อยู่เช่น lib หรือ build ทำตาม link นี้เลยละกัน
https://stackoverflow.com/questions/125 ... and-in-git
ซึ่งก็อาจจะต้องใช้คำสั่งนี้ด้วย
> type NUL > .gitignore
9. บางทีเราต้องแก้ code ไปในทิศทางที่ควรแยกไปทำ ก็ต้องไป New branch ใน host เช่น gitlab ก่อน แล้วค่อยใช้คำสั่ง
> git checkout -b your-new-branch<br/>
> git branch
10. use proxy
https://stackoverflow.com/questions/783 ... oxy-server
> git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080<br/>
> change proxyuser to your proxy user<br/>
> change proxypwd to your proxy password<br/>
> change proxy.server.com to the URL of your proxy server<br/>
> change 8080 to the proxy port configured on your proxy server<br/>
> If you decide at any time to reset this proxy and work without proxy:<br/>
> <br/>
> Command to use:<br/>
> <br/>
> git config --global --unset http.proxy<br/>
> Finally, to check the currently set proxy:<br/>
> <br/>
> git config --global --get http.proxy<br/>

reference<br/>
https://confluence.atlassian.com/bitbuc ... 39767.html
