Markdownファイルを作成してreveal.jsで表示する  

(brew instal node.js # install node.js)  
(npm install -g grunt-cli # install grunt)  

cd <parent_dir>  
git clone https://github.com/hakimel/reveal.js.git <local_repository_name>  
cd <local_repository_name>  
npm install # reveal.jsをビルド  
git checkout -b gh-pages origin/gh-pages  

(brew install nginx # webサーバーをインストール)  
(nginx # webサーバーを起動)  
(ln -s <local_repository_name> /usr/local/var/www/ # webサーバーのコンテンツディレクトリにシンボリックリンクを作成)  
(http://localhost:8080/<local_repository_name>/ # ブラウザーでアクセス)  

.git/configを編集する  
- reveal.jsがoriginになっているのを、適当な別名に変更する (例: revealjs)  
- reveal.jsを使用したい自分のリポジトリをoriginとして追加  
- 例:  
```
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
    ignorecase = true
    precomposeunicode = true
[remote "origin"]
    url = git@github.com:Metro-SatoMakoto/LT201512.git
    fetch = +refs/heads/*:refs/remotes/origin/*
    pushurl = git@github.com:Metro-SatoMakoto/LT201512.git
[branch "master"]
    remote = origin
    merge = refs/heads/master
[branch "gh-pages"]
    remote = origin
    merge = refs/heads/gh-pages
[remote "revealjs"]
    url = https://github.com/hakimel/reveal.js.git
    fetch = +refs/heads/*:refs/remotes/revealjs/*
```  

masterブランチをorigin(つまりreveal.jsを使用したい自分のリポジトリ)にpush  
- 間違ってrevea.jsにpushしないように注意  
- コンフリクトしたらなんとか解決してコミットする  

gh-pagesブランチをorigin(つまりreveal.jsを使用したい自分のリポジトリ)にpush  
- 間違ってrevea.jsにpushしないように注意  
- コンフリクトしたらなんとか解決してコミットする  

reveal.js本家のREADME.mdに従って、External Markdownを使えるようにindex.htmlを編集する  
- <body>タグの<div class=xxx を探す  
- <div class=xxx の開始タグから閉じタグまで全て削除  
- 削除した箇所に、README.mdに従って以下を追加  
  多分バージョンによって変わるのでちゃんとREADME.mdを読む  

  ```
  <div class="reveal">
      <div class="slides">
      <section data-markdown="example.md"  
               data-separator="^\n\n\n"  
               data-separator-vertical="^\n\n"  
               data-separator-notes="^Note:"  
               data-charset="iso-8859-15">
      </section>
      </div>
  </div>
  ```  

上のexample.mdというファイル名のファイルを用意してMarkdownを書く
まだ上手くいかない!!
