Welcome to the QiNiu-Backup-Linux wiki!  
  
Removing leading `/’ from member names  
并不是一个错误，而是一个警告。就是你在用tar打包一个绝对路径，要去除  
这个警告的话请在在执行tar操作之前先cd到要打包的文件所在的路径。  

压缩目录  
tar -czvPf 压缩包名称.tar.gz /home/备份目录/  
解压压缩包  
tar -xzvPf 压缩包名称.tar.gz