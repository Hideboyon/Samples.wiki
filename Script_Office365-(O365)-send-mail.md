# Motivation
  
> ※2020/5/20 update
> Due to the change of our office policy, Office 365 to 2-step authentication(SMS authentication),the following script now > generates an authentication error.
  
I am using office365(O365)for my company's email. I used to do the daily manual work extracting attachments from a particular email, but it was a lot of work, so I decided to automate it by Python.

# 作ろうと思ったモチベーションとか

> ※2020/5/20更新
> Office365 が2段階認証（SMSによる認証）になったため、下記スクリプトで認証エラーが出るようになった。。。
  
Office 365(O365)を会社のメールで使っていたので、特定のメールを吸い出して添付府ファイルをDL、そこからデータ整形して再度メールで送信というのを手作業で毎日やっていた。が、めんどうなので自動化しようと思ったのがきっかけ。

※このスクリプトはO365の自分のメールアカウントを使って、メールを送信するだけのもの。

# 注意したところ

# スクリプト概要

## 参考にしたページのリンク集
シンプルな説明で一番わかりやすかった  
↓  
Python で Office 365 からメールを送信する 
http://honeotech.hatenablog.com/entry/2018/01/03/023911