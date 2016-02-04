### 모니터링 대상
* 응답 시간
  * 어플리케이션의 평균/최저/최대 응답시간 확인
  * DB의 평균/최저/최대 응답시간 확인
  * DB쿼리당 응답시간 확인

* CPU 사용률
  * 디스크 I/O (%iowait)
  * 시스템 공간 사용률 (%system)
  * 사용자 공간 사용율 (%user)

* 네트워크 부하
  * mptstat 명령어 사용
  * %irq
  * %soft

* 동시접속 수 및 스톨
  * 스톨(Stall) 상태란 시스템이 다운되지는 않았지만 성능이 극단적으로 저하된 상태
  * 모니터링 정보 확인

* 초당 SQL문의 실행 횟수
  * RDBMS 제품마다 초당 SQL 실행 횟수를 파악할 수 있는 도구가 있는지 확인

* DB 접속 상태
  * SQLRelay의 DB접속 상태 확인
  * Retry의 횟수가 일정 기준이상이 된다면 문제가 발생할 상황

* DB 내부 상태
  * RDBMS 제품마다 내부 상태를 확인할 수 있는 도구가 있는지 확인

* 하드디스크 여유 공간
  * 디스크 공간을 모니터링 할 수 있는 도구
  * 로그파일등 계속 증가하는 요소들의 관리
 
 
### Dashboard
* Keen IO
  * https://github.com/keen/dashboards
<img src="https://camo.githubusercontent.com/a294bbeb78340c703f12a7eb1f8cebe1da1fe3dc/687474703a2f2f636c2e6c792f696d6167652f3154336130583430327230572f53637265656e25323053686f74253230323031342d31302d32392532306174253230332e33352e3034253230414d2e706e67" width=600>

 
* Nagios
 * https://www.nagios.org/
<img src="http://www.intuittech.my/images/nagios_xi_dashboard_big.png" width=600>
 
 
* Glances
  * https://github.com/nicolargo/glances
  * Install glances
  * Running web mode : $ glances -w
<img src="https://camo.githubusercontent.com/4cda268098365f394ac13457e248eadf542d9a03/68747470733a2f2f7261772e6769746875622e636f6d2f6e69636f6c6172676f2f676c616e6365732f6d61737465722f646f63732f696d616765732f73637265656e73686f742d776964652e706e67" width=600>

 
* Pinpoint
  * https://github.com/naver/pinpoint
  * Features
    * ServerMap
    * Request/Response Scatter Chart
    * CallStack
    * Inspector
<img src="https://github.com/naver/pinpoint/raw/master/doc/img/ss_server-map.png" width=600>
<img src="https://github.com/naver/pinpoint/raw/master/doc/img/ss_call-stack.png" width=600>
<img src="https://github.com/naver/pinpoint/raw/master/doc/img/ss_inspector.png" width=600>
<img src="https://github.com/naver/pinpoint/raw/master/doc/img/pinpoint-architecture.png" width=600>

 
* Zabbix
 
* Zenos
 
* collectd
 
* newrelic
 
* whatap.io

* Graylog2
 
 