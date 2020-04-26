- `bin/rails`  
https://qiita.com/jnchito/items/c5a0848144203dce6e26

- Qiitaのいいねが少ない記事はあまり参考にしない。  
 
- CarrierWaveとrefileは一緒に使わない。→データの保存形式が違うため。  
  
- 本番環境でJqueryが読み込まれない。→application.jsの順序に注意。
  
- 本番環境で画像が表示されない。(CarrierWave使用時)→nginxファイルに権限付与。  
  `location ^~ /uploads/ {
        root /home/ec2-user/<アプリ名>/public;
    }`
