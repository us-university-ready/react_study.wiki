여기에 자동 배포도 테스트할겸 `travis encrypt` 명령어로 ssh 키 만들어서 배포하려 했는데

```root@ubuntu-1804lts-aa9274:~# gem install travis
Building native extensions. This could take a while...
ERROR:  Error installing travis:
	ERROR: Failed to build gem native extension.
    current directory: /var/lib/gems/2.5.0/gems/ffi-1.11.1/ext/ffi_c
/usr/bin/ruby2.5 -r ./siteconf20190905-8799-moezxk.rb extconf.rb
checking for ffi.h... *** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.
```

위 오류가 터지면서 설치가 안된다...

원인은 ruby 버전이 맞긴 하나 너무 높다거나 낮은 문제가 아니다.

[Travis rubies](http://rubies.travis-ci.org)에 들어가면 운영체제별로 지원되는 버전이 다르다.

18.04기준으로 `2.5.6`으로 버전을 변경하니 정상 동작한다.