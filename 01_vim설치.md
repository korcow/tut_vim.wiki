# vim 설치하기

[![동영상](https://i.ytimg.com/vi/SSu822Lgta8/0.jpg)](https://youtu.be/SSu822Lgta8 "동영상")

대부분의 Unix계열은 기본으로 vim이 설치 되어 있습니다.
vim은 별도로 설치 하지 않아도 됩니다.
윈도우 계열은 vim.org에서 자신의 운영체제에 맞는 버젼을 다운받아 설치 하면 됩니다.
Unix계열은 gui를 사용 한다면 편의상 gvim을 설치하는 것이 좋습니다. 그래야 클립보드를 사용할 수 있습니다.

설치 방법은 아래와 같습니다.

```sh
#red hat 계열
$ sudo yum install gvim 

# macos
$ brew install macvim

# debian 계열
$ suso apt-get install gvim
```

``.bash_profile`` 또는 ``.profile``에 다음과 같이 alias를 추가 합니다.

``sh
alias vi=gvim -v
``

새로고침 
