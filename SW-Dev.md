### Windows에서 Linux 사용하기 (Windows Subsystem for Linux 설치)
* 참조: https://wh00300.tistory.com/15
* 참조(더 자세히): https://www.wsgvet.com/ubuntu/160
* ubuntu 설치
* Windows Power Shell 또는 cmd에서 bash/wsl 입력하면 linux모드로 변경. 종료는 exit 명령어.
* WSL을 WSL2로 업데이트
  > Powershell에서 명령어 실행 `wsl --set-default-version 2`  
    에러 메세지 발생 "Please enable the Virtual Machine Platform Windows feature and ensure virtualization is enabled in the BIOS."  
    Turn Windows Features on or off 후 Virtual Machine Platform 활성화하는 것을 이전 단계에 안해서 발생. 이 단계 거치니 업데이트 정상 완료  
* ubuntu 설치는 Microsoft Store에서 가능하나, 회사 정책상 사용 못하므로, 별도 다운로드 실행  
  https://docs.microsoft.com/en-us/windows/wsl/install-manual
* Set up a WSL development environment: 해당 문서 참조해서 설치된 ubuntu 시작  
  https://docs.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password  
  https://www.wsgvet.com/ubuntu/160  
  > 에러메세지  
  `WslRegisterDistribution failed with error: 0x800701bc 
   Error: 0x800701bc WSL 2 requires an update to its kernel component. For information please visit https://aka.ms/wsl2kernel`  
   Download the Linux kernel update package 로 해결 (이것도 앞에 가이드에 있는 스텝인데, 안하고 넘어갔었음)
* ubuntu: kongja99/J00~!  
* Install Windows Terminal(아래 중 Github을 통해 설치)  
  https://docs.microsoft.com/en-us/windows/wsl/install-manual  
  https://docs.microsoft.com/en-us/windows/terminal/  
  https://github.com/microsoft/terminal/blob/main/README.md  
  설치 및 설정 참조: https://blog.naver.com/asa4209/222115527345 https://blog.naver.com/rinjyu/222594544445  
  파일 다운로드 후 Powershell에서 명령어 실행 `Add-AppxPackage Microsoft.WindowsTerminal_<versionNumber>.msixbundle`  

### Unix/Linux Command Reference
[참고사이트](https://codingcoding.tistory.com/696)

### Network Port 의미
* 포트(port)란?  
우편물 배송에 비유하면 단순 집주소만으로는 누구에게 전달할지 명확하지 않습니다. 집주소와 더불어 받는 사람 이름까지 적어줘야 정확한 배송이 되는데요. 이 때, 집주소에 해당하는 것이 IP이고, 받는 사람 이름에 해당하는 것이 Port 입니다.  
* 포트(port) 범위
포트번호 범위: 0~65535, 16비트 숫자로 되어있음  
0 ~ 1023: 잘알려진 포트(well-known port), 웹서버나 메일서버같은 일반적인 프로그램들이 사용  
1024 ~ 49151: Registered Port, 잘알려져있지 않은 프로그램들이 사용  
49152 ~ 65535: 동적포트(Dynamic Port), 서버가 클라이언트 식별시 사용  
* 일반적인 포트 번호  
프로토콜	| 명령어	 | 포트번호  
Echo	echo	7  
Daytime	daytime	13  
File Transfer	ftp	21/20  
Secure Shell	ssh	22  
Telnet Ternimal	telnet	23  
Simple Mail Transfer	smtp	25  
Domain Name Service	domain	53  
Trivial File Transfer	tftp	69  
Finger	finger	79  
HyperText transfer	http	80/84/8000  
NetNews	nntp	119  

### VI Editor 명령어
[VI 에디터 명령어 정리표](https://terms.naver.com/entry.naver?docId=4125944&cid=59321&categoryId=59321&expCategoryId=59321)  

### Windows에서 Oracle ODBC 설정
https://www.oracle.com/database/technologies/releasenote-odbc-ic.html  
참고: https://blog.naver.com/yug311861/222576602658  
* 파일 다운로드  
  https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html  
  ※ Basic Package(또는 Basic Light Package) 다운로드, 그 아래 'ODBC Package' 다운로드  
* 압축해제  
  단, 위 두 파일을 같은 폴더에 해제한다. (C:\PGM\Oracle_ODBC)
* 설치파일 실행  
  odbc_install.exe 실행  
* Path 추가  
  환경 변수 >> 시스템 변수 >> Path 에 위 경로를 추가한다  
  (참고: https://blog.naver.com/wayfater/221836987018 )  
* 환경변수 생성  
  TNS_ADMIN 생성하여 경로 추가 (C:\PGM\Oracle_ODBC)  
  ※ 단, tnsnames.ora 파일이 존재해야 한다.  

### Oracle 쿼리
https://blog.naver.com/poi7055/222635251680

### DBeaver Tibero 드라이버 추가
https://blog.naver.com/sisosw/221562085589

### Linux 서버 용량 확인
* 하위 1개 디렉토리까지의 용량 확인: $ du -h --max-depth=1  
* 명령어  
df : 디스크 남은 용량 확인 (기본 명령어)  
df -k : 킬로바이트 단위로 남은 용량 확인  
df -m : 메가 바이트 단위로 남은 용량 확인  
df -h : 깔끔하게 보여줌  
df . : 현재 디렉토리가 포함된 파티션의 남은 용량 확인  
du : 현재 디렉토리에서 서브 디렉토리까지 용량 확인  
du -a : 현재 디렉토리의 사용량 파일단위로 출력  
du -s : 총 사용량  
du -h : 깔끔하게 보여줌  
du -sh * : 한단계 서브 디렉토리 기준으로 보여줌  

### CentOS 프로세스 확인(ps) 및 죽이기(kill) 명령어
* https://121202.tistory.com/45

### VS Code Remote Development 환경 구성
* Remote Development using SSH https://code.visualstudio.com/docs/remote/ssh
* Remote Development Tips and Tricks https://code.visualstudio.com/docs/remote/troubleshooting#_installing-a-supported-ssh-client

### gitlab 작업하기 
* gitlab에서 작업하기 https://www.bearpooh.com/54
* vs code with gitlab https://talkit.tistory.com/728

