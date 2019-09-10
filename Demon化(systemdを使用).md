# デーモン化
## unitファイルを作成
* ファイルの配置場所は、「/etc/systemd/system/」へ配置

　　例）

　　ファイル名：*****.service


　　[unit]

　　Description = ****** ←サービス名

　　[Service]

　　ExecStart=python /home/pi/systemd/****.py ←実行したいプログラム

　　Type=simple

　
　[Install]

　　WantedBy=multi-user.target


## 上記ファイルが正常に設定されているかの確認

　例）

 　　$ systemctl list-unit-files --type=service


　　UNIT FILE                              STATE   

　　(略)

　　*****.service                    disable  

　　(略)


## デーモンとして動かす場合

　　 $ systemctl enable *****.service


## 正常に起動しているかの確認

　　 $ systemctl status *****.service