# B4-1 컴퓨터가 알아서 자기 상태를 점검하게 만들기

| 번호 | 항목 |  |
|:---:|------|------|
| 1 | [개발 환경](#개발-환경) | - |
| 2 | [수행내역](#수행내역) | - |
| 3 | [필수 증거 자료](#필수-증거-자료) | - |
| 4 | [-](#-) | - |
| - | [기타](#기타1) | 과제 목표, 기능 요구사항, 최종 결과물, 제약사항 |

## 메모
✅
|  | 증빙 항목 |  
| --- | --- | 
|  | SSH 포트 변경(20022) 및 Root 원격 접속 차단 설정 확인 내역 | 
|  | 방화벽(UFW 또는 firewalld) 활성화 및 20022/tcp, 15034/tcp만 허용 내역 | 
|  | 계정/그룹(agent-admin/dev/test, agent-common/core) 생성 확인 내역 |  
|  | 디렉토리 구조 및 권한(ACL 포함) 확인 내역 |  
|  | 앱 Boot Sequence 5단계 [OK] 및 “Agent READY” 확인 내역 |  
|  | monitor.sh 실행 결과(프로세스/포트/리소스/경고) 내역 |  
|  | /var/log/agent-app/monitor.log 누적 기록 확인(최근 라인) 내역 |  
|  | crontab 매분 실행 등록 및 자동 실행 확인(1분 후 로그 증가) 내역 |  
<br>

## 개발 환경
orbstack - linux - Ubuntu 22.04 LTS 또는 동등 리눅스 환경
x86_64
<br><br>

## 수행내역
- 설정/명령어 기록 (SSH 포트, 방화벽 규칙, 계정/그룹/ACL, 디렉토리/권한, 환경 변수, cron 등록 등)

    <details>
        
        ```
        # 1. 환경준비
        orb create ubuntu:jammy agent    # Ubuntu 22.04(jammy) 머신 agent 생성 (아이맥 터미널)
        orb list                         # 머신 목록 확인 (agent, running)
        orb -m agent                     # agent 머신 안으로 접속
        
        lsb_release -a                   # OS 버전 확인 (Release 22.04, Codename jammy)
        uname -m                         # CPU 구조 확인 (x86_64 → x86 바이너리 사용)
        sudo apt update && sudo apt install -y openssh-server ufw cron acl   # SSH 서버, 방화벽, cron, ACL 도구 설치
        which sshd ufw cron setfacl      # 설치 경로 확인
        
        ls /mnt/mac/Users/               # 맥 사용자 폴더 확인 (OrbStack 은 맥 파일을 /mnt/mac 으로 보여 줌)
        cp /mnt/mac/Users/aever1443475/Downloads/agent-app/agent-app-linux-x86 /tmp/agent-app   # 앱 바이너리를 /tmp/agent-app 으로 복사
        ls -l /tmp/agent-app             # 복사 확인 (크기가 0 이 아니어야 함)
        
        # 2. 그룹, 계정, 디렉토리, 권한
        # 그룹과 계정 생성
        sudo groupadd agent-common       # 공용 그룹 (admin, dev, test)
        sudo groupadd agent-core         # 핵심 그룹 (admin, dev)
        sudo useradd -m -s /bin/bash agent-admin   # 운영/관리 계정 (cron 실행자)
        sudo useradd -m -s /bin/bash agent-dev     # 개발 계정 (monitor.sh 작성자)
        sudo useradd -m -s /bin/bash agent-test    # QA/테스트 계정
        sudo usermod -aG agent-common,agent-core agent-admin   # admin 을 두 그룹에 추가
        sudo usermod -aG agent-common,agent-core agent-dev     # dev 를 두 그룹에 추가
        sudo usermod -aG agent-common agent-test               # test 는 agent-common 에만 추가
        
        # 증거 3번: 계정/그룹 확인
        id agent-admin; id agent-dev; id agent-test     # 계정별 소속 그룹
        getent group agent-common agent-core            # 그룹별 구성원
        
        # 디렉토리 생성
        export AGENT_HOME=/home/agent-admin/agent-app   # 앱 기준 폴더 변수 (새 터미널마다 다시 입력)
        sudo mkdir -p $AGENT_HOME/{upload_files,api_keys,bin} /var/log/agent-app   # 하위 폴더와 로그 폴더 생성
        
        # 소유자, 그룹, 권한
        sudo setfacl -m g:agent-common:x /home/agent-admin   # 홈 폴더에 agent-common 통과(x) 권한만 ACL 로 추가
        sudo chown agent-admin:agent-common $AGENT_HOME     # 앱 폴더 소유자/그룹
        sudo chmod 750 $AGENT_HOME                          # 소유자 rwx, 그룹 r-x
        sudo chown agent-admin:agent-common $AGENT_HOME/upload_files   # upload_files: agent-common 소유
        sudo chmod 2770 $AGENT_HOME/upload_files             # 소유자·그룹 rwx + setgid
        sudo chown agent-admin:agent-core $AGENT_HOME/api_keys /var/log/agent-app   # api_keys, 로그: agent-core 전용
        sudo chmod 2770 $AGENT_HOME/api_keys /var/log/agent-app
        sudo chown agent-dev:agent-core $AGENT_HOME/bin     # bin: agent-dev 가 monitor.sh 를 작성
        sudo chmod 2770 $AGENT_HOME/bin
        sudo setfacl -m d:g:agent-common:rwx,d:o::- $AGENT_HOME/upload_files                # 기본 ACL: 앞으로 생기는 파일도 그룹 rwx, others 차단
        sudo setfacl -m d:g:agent-core:rwx,d:o::- $AGENT_HOME/api_keys /var/log/agent-app
        
        # 디렉토리/권한/ACL 확인
        sudo ls -ld /home/agent-admin $AGENT_HOME $AGENT_HOME/upload_files $AGENT_HOME/api_keys $AGENT_HOME/bin /var/log/agent-app   # 소유자, 그룹, 권한
        sudo getfacl /home/agent-admin $AGENT_HOME/upload_files $AGENT_HOME/api_keys /var/log/agent-app   # ACL
        sudo -u agent-test ls /var/log/agent-app        # agent-test 는 거부되어야 정상 (Permission denied)
        sudo -u agent-test ls $AGENT_HOME/api_keys      # 거부되어야 정상
        sudo -u agent-test touch $AGENT_HOME/upload_files/test.txt && echo WRITE_OK   # upload_files 는 쓰기 가능
        sudo -u agent-test rm $AGENT_HOME/upload_files/test.txt                        # 테스트 파일 삭제
        
        # 3. 키 파일, 환경변수, 앱 실행
        # 바이너리 배치
        sudo install -o agent-admin -g agent-core -m 750 /tmp/agent-app $AGENT_HOME/agent-app   # 실행 위치로 복사하며 소유자·그룹·권한(750) 지정
        sudo ls -l $AGENT_HOME/agent-app    # 확인
        
        # 키 파일
        echo 'agent_api_key_test' | sudo tee $AGENT_HOME/api_keys/secret.key >/dev/null   # 앱이 실제로 읽는 키 파일
        sudo cp $AGENT_HOME/api_keys/secret.key $AGENT_HOME/api_keys/t_secret.key         # 요구사항 문서의 이름으로도 복사
        sudo chown agent-admin:agent-core $AGENT_HOME/api_keys/secret.key $AGENT_HOME/api_keys/t_secret.key
        sudo chmod 660 $AGENT_HOME/api_keys/secret.key $AGENT_HOME/api_keys/t_secret.key   # 소유자와 그룹만 읽기/쓰기
        sudo ls -l $AGENT_HOME/api_keys     # 확인
        
        # agent-admin 의 .bashrc 에 환경변수 5줄 추가
        sudo tee -a /home/agent-admin/.bashrc >/dev/null <<'EOF'
        
        # agent-app 환경변수
        export AGENT_HOME=/home/agent-admin/agent-app
        export AGENT_PORT=15034
        export AGENT_UPLOAD_DIR=$AGENT_HOME/upload_files
        export AGENT_KEY_PATH=$AGENT_HOME/api_keys
        export AGENT_LOG_DIR=/var/log/agent-app
        EOF
        sudo grep AGENT_ /home/agent-admin/.bashrc    # 확인 (5줄)
        
        # 증거 5번: agent-admin 으로 앱 실행 (포그라운드)
        sudo runuser -l agent-admin       # agent-admin 로그인 셈로 전환 (비밀번호 없이)
        whoami                            # agent-admin 확인
        echo $AGENT_KEY_PATH              # 환경변수 적용 확인
        cd $AGENT_HOME && ./agent-app     # 앱 실행: Boot 5단계 [OK] + Agent READY 화면 캡처 (종료는 Ctrl+C)
        
        # 백그라운드 실행 (이후 단계에서 앱이 떠 있어야 함)
        nohup ./agent-app > $AGENT_HOME/agent-app.out 2>&1 &   # 터미널을 닫아도 계속 실행
        sleep 3                                                # 부팅 대기
        ps -eo pid,ppid,user,comm,args | grep '[a]gent-app'    # 프로세스 확인 (부모/자식 2개)
        ss -tulnp | grep 15034                                 # 15034 LISTEN 확인
        tail -3 /var/log/agent-app/agent_app.log               # 앱 로그 확인
        exit                                                   # agent-admin 세션에서 나와 기본 사용자로 복귀
        
        # 4. monitor.sh 작성과 실행
        sudo runuser -l agent-dev         # agent-dev 로 전환 (비밀번호 없이)
        whoami                            # agent-dev 확인
        cat > /home/agent-admin/agent-app/bin/monitor.sh <<'EOF'
        (여기에 monitor.sh 소스 전문. 첫 줄 #!/usr/bin/env bash 부터 exit 0 까지, 별도 첨부 파일 참고)
        EOF
        chmod 750 /home/agent-admin/agent-app/bin/monitor.sh        # 소유자 rwx, 그룹 r-x (요구사항 750)
        ls -l /home/agent-admin/agent-app/bin/monitor.sh            # -rwxr-x--- agent-dev agent-core 확인
        exit                                                        # 기본 사용자로 복귀
        
        # 증거 6번: agent-admin 으로 수동 실행 (앱이 떠 있는 상태)
        sudo runuser -l agent-admin       # agent-admin 으로 전환
        $AGENT_HOME/bin/monitor.sh; echo "exit=$?"   # 실행 후 종료 코드 출력 (0 = 정상)
        
        # 증거 7번: 로그 누적 확인
        tail -n 3 /var/log/agent-app/monitor.log     # 최근 로그 3줄 (요구사항 포맷)
        
        # 선택: 실패 케이스 (exit=1 확인)
        pkill -x agent-app                            # 앱을 종료해 실패 상황 생성
        $AGENT_HOME/bin/monitor.sh; echo "exit=$?"   # [ERROR] 출력 + exit=1
        cd $AGENT_HOME && nohup ./agent-app > $AGENT_HOME/agent-app.out 2>&1 &   # 앱 다시 실행
        exit                                          # 기본 사용자로 복귀
        
        # 5. cron 등록
        sudo systemctl enable --now cron      # cron 서비스 시작 + 부팅 시 자동 시작
        sudo runuser -l agent-admin           # agent-admin 으로 전환 (이 계정의 crontab 에 등록)
        crontab - <<'EOF'
        AGENT_PORT=15034
        AGENT_LOG_DIR=/var/log/agent-app
        * * * * * /home/agent-admin/agent-app/bin/monitor.sh >> /var/log/agent-app/monitor_cron.out 2>&1
        EOF
        # 위 3줄: 환경변수 2개 + 매분 monitor.sh 실행 (출력은 monitor_cron.out 에 저장)
        
        # 증거 8번: 등록 확인
        crontab -l                            # 등록 내용 확인 (3줄)
        
        # 증거 7번, 8번: 자동 실행 확인 (로그 줄 수 증가)
        wc -l /var/log/agent-app/monitor.log      # 현재 로그 줄 수
        sleep 70                                  # 1분 이상 대기
        wc -l /var/log/agent-app/monitor.log      # 줄 수가 늘어났는지 확인
        tail -n 5 /var/log/agent-app/monitor.log  # 최근 로그 5줄
        exit                                      # 기본 사용자로 복귀
        
        systemctl is-active cron                                  # cron 서비스 상태 (active)
        sudo journalctl -u cron --since "5 min ago" | tail -n 5   # cron 실행 기록 (monitor.sh 실행 줄)
        
        # 6. SSH 포트, Root 차단, 방화벽
        # SSH 설정 변경
        sudo cp -n /etc/ssh/sshd_config /etc/ssh/sshd_config.bak   # 변경 전 백업 (이미 있으면 덮어쓰지 않음)
        sudo sed -i -E 's/^#?[[:space:]]*Port[[:space:]]+.*/Port 20022/; s/^#?[[:space:]]*PermitRootLogin[[:space:]]+.*/PermitRootLogin no/' /etc/ssh/sshd_config   # Port 20022, PermitRootLogin no 로 변경
        
        # 설정 확인
        grep -nE '^(Port|PermitRootLogin)' /etc/ssh/sshd_config   # 파일에 적힌 값
        sudo sshd -t && echo CONFIG_OK                             # 설정 문법 검사
        sudo sshd -T | grep -E '^(port|permitrootlogin)'           # 실제 적용된 값 (port 20022, permitrootlogin no)
        
        # 방화벽 (allow 를 먼저, enable 은 마지막에)
        sudo ufw default deny incoming    # 들어오는 연결 기본 차단
        sudo ufw default allow outgoing   # 나가는 연결 기본 허용
        sudo ufw allow 20022/tcp          # SSH 새 포트 허용
        sudo ufw allow 15034/tcp          # 앱 포트 허용
        sudo systemctl restart ssh        # sshd 를 새 포트로 재시작
        sudo ufw --force enable           # 방화벽 활성화
        
        # 방화벽 확인
        sudo ufw status verbose                 # Status: active, 20022/tcp 와 15034/tcp 만 ALLOW
        sudo ss -tulnp | grep -E 'sshd|15034'   # sshd 가 :20022 에서 LISTEN (증거 1번에도 사용)
        
        # 접속 검증
        ssh -p 22 localhost                                          # 예전 포트 22: Connection refused 여야 정상
        ssh -o NumberOfPasswordPrompts=1 -p 20022 root@localhost    # root 접속 시도: 비밀번호 아무 값 입력 → Permission denied 가 정상
        sudo journalctl -u ssh --since "10 min ago" | grep -i root | tail -n 5   # (선택) root 로그인 거부 기록
        ```
    </details>

<br>

## 필수 증거 자료
1. SSH 포트 변경(20022) 및 Root 원격 접속 차단 설정 확인 내역

    ☑️ **포트변경 전후 확인**
    ```
    grep -nE '^(Port|PermitRootLogin)' /etc/ssh/sshd_config
    sudo sshd -t && echo CONFIG_OK
    sudo sshd -T | grep -E '^(port|permitrootlogin)'
    ```
    <img width="854" height="92" alt="포트변경1" src="https://github.com/user-attachments/assets/90e1bfd6-0ba0-404b-a809-d6fc1ddfff50" />
    <img width="689" height="121" alt="포트 변경" src="https://github.com/user-attachments/assets/dd3d0647-6e50-47cb-94c1-020ec8a2d37f" />

    ☑️ **원격 접속 차단 내역**
    ```
    # sshd 가 어느 포트에서 LISTEN 하는지 확인
    sudo ss -tulnp | grep sshd         
    # 예전 포트(22)로 접속 시도 → 실패해야 정상
    ssh -p 22 localhost                
    ```
    <img width="828" height="85" alt="listen" src="https://github.com/user-attachments/assets/50edbc2f-cfa5-403c-98c0-3c95f8d6112e" />
    
    ```
    # 새 포트로 root 접속 시도
    ssh -p 20022 root@localhost        
    ```
    <img width="552" height="122" alt="스크린샷 2026-12-17 오후 7 53 03" src="https://github.com/user-attachments/assets/fb92f56d-5b90-4f9f-8b5d-ec0ec60497b8" />

    
<br>

2. 방화벽(UFW 또는 firewalld) 활성화 및 20022/tcp, 15034/tcp만 허용 내역

   ☑️ **방화벽 활성화**
   ```
   # 들어오는 연결은 기본적으로 모두 차단
   sudo ufw default deny incoming     
   # 나가는 연결은 기본적으로 허용
   sudo ufw default allow outgoing    
   # SSH(새 포트) 허용
   sudo ufw allow 20022/tcp           
   # 앱 포트 허용
   sudo ufw allow 15034/tcp           
   # sshd 를 새 포트(20022)로 재시작
   sudo systemctl restart ssh         
   
   sudo ufw --force enable
   ```
   <img width="634" height="257" alt="방화벽 활성화" src="https://github.com/user-attachments/assets/12ecca1b-a22c-4164-bbce-a4d8edf00125" />

   ☑️ **허용 내역**
   ```
   # 방화벽 상태와 허용 규칙 확인
   sudo ufw status verbose
   ```
   <img width="827" height="275" alt="허용 내역" src="https://github.com/user-attachments/assets/c5eabf0c-e842-4308-b37b-07ee623166b5" />

<br>

3. 계정/그룹(agent-admin/dev/test, agent-common/core) 생성 확인 내역

    ☑️ **계정별 소속 그룹 확인**
    ```
    id agent-admin; id agent-dev; id agent-test
    ```
    <img width="959" height="56" alt="계정:그룹 생성" src="https://github.com/user-attachments/assets/58169003-f1b7-4676-b465-053e6387bca4" />

    ☑️ **그룹별 구성원 확인**
    ```
    # 
    getent group agent-common agent-core            
    ```
    <img width="484" height="37" alt="그룹별 구성원 확인" src="https://github.com/user-attachments/assets/6b2a2457-afd9-433d-bc6d-e90082b679ed" />
    
<br>

4. 디렉토리 구조 및 권한(ACL 포함) 확인 내역

    ☑️ **소유자, 그룹, 권한 확인**
    ```
    sudo ls -ld /home/agent-admin $AGENT_HOME $AGENT_HOME/upload_files $AGENT_HOME/api_keys $AGENT_HOME/bin /var/log/agent-app
    ```
    <img width="876" height="111" alt="소유자,그룹,권한 확인" src="https://github.com/user-attachments/assets/61c71181-f5bc-48ba-8bfe-3ebbbdacf85a" />

    ☑️ **ACL 확인**
    ```
    sudo getfacl /home/agent-admin $AGENT_HOME/upload_files $AGENT_HOME/api_keys /var/log/agent-app
    ```
    <img width="480" height="382" alt="ACL 1" src="https://github.com/user-attachments/assets/aa1c8cef-ebb3-4c7c-8b28-1d322475689f" />
    <img width="480" height="457" alt="ACL 2" src="https://github.com/user-attachments/assets/88a390d8-95b9-4951-978e-e7293d0f73a3" />

    ```
    # agent-test 로 로그 폴더 열람 시도 → 거부되어야 정상
    sudo -u agent-test ls /var/log/agent-app
    # agent-test 로 키 폴더 열람 시도 → 거부되어야 정상
    sudo -u agent-test ls $AGENT_HOME/api_keys           
    ```
    <img width="778" height="79" alt="denied" src="https://github.com/user-attachments/assets/9e768c79-d732-4ccb-b37e-a911172507b7" />

    ```
    # 파일 생성에 성공하면 WRITE_OK 출력
    sudo -u agent-test touch $AGENT_HOME/upload_files/test.txt && echo WRITE_OK
    # 테스트 파일 삭제
    sudo -u agent-test rm $AGENT_HOME/upload_files/test.txt                        
    ```
    <img width="1057" height="55" alt="write ok" src="https://github.com/user-attachments/assets/d02122f8-e112-47ba-b2d5-57e76fd0509e" />
    
<br>

5. 앱 Boot Sequence 5단계 [OK] 및 “Agent READY” 확인 내역

    ☑️ **앱 폴더로 이동해 앱을 포그라운드로 실행**
    ```
    cd $AGENT_HOME && ./agent-app
    ```
    <img width="599" height="194" alt="폴더 이동해 앱 실행1" src="https://github.com/user-attachments/assets/0dae1d19-7144-473a-88e2-1700571eea30" />
    <img width="640" height="784" alt="폴더 이동해 앱 실행2" src="https://github.com/user-attachments/assets/0ee15548-9fa0-4681-b005-5274933df3cd" />
    <img width="640" height="391" alt="앱 폴더로 이동해 앱을 포그라운드로 실행3" src="https://github.com/user-attachments/assets/a6944ab2-91bf-4085-91fe-fed30ae88b98" />
    
    <br>

6. monitor.sh 실행 결과(프로세스/포트/리소스/경고) 내역
    
    ☑️ **스크립트 실행 후 종료 코드 출력 (0 = 정상)**
    ```
    $AGENT_HOME/bin/monitor.sh; echo "exit=$?"
    ```
    <img width="555" height="92" alt="monitor sh 실행결과" src="https://github.com/user-attachments/assets/b72f3d79-2fcd-4b1c-a309-10b6d9d37027" />

    ☑️ **실패 케이스**
   
    <img width="529" height="45" alt="스크린샷 2026-12-16 오후 9 20 31" src="https://github.com/user-attachments/assets/637a15c2-43de-44c2-9425-9c214e754666" />
        
<br>

7. /var/log/agent-app/monitor.log 누적 기록 확인(최근 라인) 내역

    ☑️ **최근 로그 5줄 확인**
    ```
    sudo tail -n 5 /var/log/agent-app/monitor.log
    ```
    <img width="626" height="91" alt="누적기록 확인" src="https://github.com/user-attachments/assets/8413f78e-e7c8-49df-96f7-ccc4202b6486" />


    
<br>

8. crontab 매분 실행 등록 및 자동 실행 확인(1분 후 로그 증가) 내역 

    ☑️ **cron 서비스 확인 및 등록**
    ```
    # agent-admin 의 등록 내용 확인
    crontab -l
    
    # cron 서비스 상태 확인
    systemctl is-active cron
    ```
    <img width="690" height="121" alt="cron서비스확인및등록" src="https://github.com/user-attachments/assets/e6ae31a6-7817-4f2f-b8f9-2746551e3015" />

    ☑️ **로그 증가 내역 확인**
   
    <img width="626" height="32" alt="1" src="https://github.com/user-attachments/assets/af4db47e-eded-41c8-87fe-ebe5a88208b0" />
    <img width="626" height="32" alt="2" src="https://github.com/user-attachments/assets/a13026b2-d5e0-4bc7-9465-5389a90bbfcf" />

    <img width="626" height="91" alt="누적기록 확인" src="https://github.com/user-attachments/assets/97a29739-08bf-47f3-975e-59d381fb6a00" />

    ☑️ **cron 서비스의 실행 기록 확인**
    ```
    sudo journalctl -u cron --since "5 min ago" | tail -n 5
    ```
    
    <img width="991" height="92" alt="cron 실행기록 확인" src="https://github.com/user-attachments/assets/e06ec3f0-791e-4abe-9f34-8a005aee90f2" />
    
<br>

## 자동화 스크립트 소스
- monitor.sh : 시스템 상태 수집 및 로깅 스크립트
  ```
  #!/usr/bin/env bash
  # cron은 PATH와 환경변수가 거의 비어 있으므로 스크립트가 직접 정의한다.
  export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
  export LC_ALL=C
    
  AGENT_PORT="${AGENT_PORT:-15034}"
  AGENT_LOG_DIR="${AGENT_LOG_DIR:-/var/log/agent-app}"
  APP_NAME="${APP_NAME:-agent-app}"
    
  LOG_FILE="$AGENT_LOG_DIR/monitor.log"
  CPU_LIMIT=20
  MEM_LIMIT=10
  DISK_LIMIT=80
  MAX_LOG_BYTES=$((10 * 1024 * 1024))
  MAX_LOG_FILES=10
    
  now()  { date '+%Y-%m-%d %H:%M:%S'; }
  info() { echo "[$(now)] [INFO] $*"; }
  warn() { echo "[$(now)] [WARNING] $*"; }
  fail() { echo "[$(now)] [ERROR] $*" >&2; exit 1; }
  # ---------- 1) Health Check (실패 시 종료) ----------
  # PyInstaller 앱은 부모/자식 2개 프로세스로 뜨므로 가장 오래된 PID(-o)를 대표로 쓴다.
  PID="$(pgrep -o -x "$APP_NAME")"
  [ -n "$PID" ] || fail "프로세스 '$APP_NAME' 가 실행 중이 아닙니다."
  info "PROCESS OK: $APP_NAME (PID:$PID)"
  
  port_listening() {
      if command -v ss >/dev/null 2>&1; then
          ss -ltnH 2>/dev/null | awk '{print $4}' | grep -Eq "[:.]${AGENT_PORT}$"
      else    # ss가 없는 환경 대비: /proc/net/tcp 의 LISTEN(0A) 상태를 직접 확인
          cat /proc/net/tcp /proc/net/tcp6 2>/dev/null \
              | awk -v h=":$(printf '%04X' "$AGENT_PORT")" '$4=="0A" && $2 ~ h"$" {f=1} END{exit !f}'
      fi
  }
  if ! port_listening; then
      fail "TCP ${AGENT_PORT} 포트가 LISTEN 상태가 아닙니다."
  fi
  info "PORT OK: TCP ${AGENT_PORT} LISTEN"
    
  # ---------- 2) 방화벽 상태 (경고만) ----------
  # 일반 계정은 'ufw status'가 root 권한을 요구하므로 누구나 읽을 수 있는 설정 파일로 확인한다.
  firewall_active() {
      if [ -r /etc/ufw/ufw.conf ] && grep -qiE '^ENABLED=yes' /etc/ufw/ufw.conf; then
          return 0
      fi
      if command -v firewall-cmd >/dev/null 2>&1 && [ "$(firewall-cmd --state 2>/dev/null)" = "running" ]; then
          return 0
      fi
      return 1
  }
  if firewall_active; then
      info "FIREWALL OK: active"
  else
      warn "방화벽(UFW/firewalld)이 비활성 상태입니다."
  fi
  
    
  # ---------- 3) 자원 수집 ----------
  read_cpu() { awk '/^cpu /{print $2+$3+$4+$5+$6+$7+$8, $5+$6}' /proc/stat; }
  
  cpu_usage() {   # /proc/stat을 1초 간격으로 두 번 읽어 사용률(%) 계산
      local t1 i1 t2 i2
      read -r t1 i1 < <(read_cpu)
      sleep 1
      read -r t2 i2 < <(read_cpu)
      awk -v t="$((t2 - t1))" -v i="$((i2 - i1))" \
          'BEGIN { if (t <= 0) print "0.0"; else printf "%.1f", (t - i) * 100 / t }'
  }
    
  mem_usage() {   # (전체 - 사용 가능) / 전체
      awk '/^MemTotal:/{t=$2} /^MemAvailable:/{a=$2} END{ if (t>0) printf "%.1f", (t-a)*100/t; else print "0.0" }' /proc/meminfo
  }
    
  disk_usage() {  # Root partition 사용률(%)
      df -P / | awk 'NR==2{gsub(/%/,"",$5); print $5}'
  }
    
  CPU="$(cpu_usage)"
  MEM="$(mem_usage)"
  DISK="$(disk_usage)"
    
  over() { awk -v v="$1" -v l="$2" 'BEGIN{exit !(v+0 > l+0)}'; }
    
    
  # ---------- 4) 임계값 경고 (경고만) ----------
  over "$CPU"  "$CPU_LIMIT"  && warn "CPU 사용률 ${CPU}% > ${CPU_LIMIT}%"
  over "$MEM"  "$MEM_LIMIT"  && warn "MEM 사용률 ${MEM}% > ${MEM_LIMIT}%"
  over "$DISK" "$DISK_LIMIT" && warn "DISK_USED ${DISK}% > ${DISK_LIMIT}%"
  
    
  # ---------- 5) 로그 용량 관리 ----------
  [ -d "$AGENT_LOG_DIR" ] || fail "로그 디렉토리가 없습니다: $AGENT_LOG_DIR"
  [ -w "$AGENT_LOG_DIR" ] || fail "로그 디렉토리에 쓸 수 없습니다: $AGENT_LOG_DIR"
    
  rotate_log() {
      [ -f "$LOG_FILE" ] || return 0
      local size
      size="$(stat -c %s "$LOG_FILE" 2>/dev/null || echo 0)"
      [ "$size" -ge "$MAX_LOG_BYTES" ] || return 0
      mv -f "$LOG_FILE" "$AGENT_LOG_DIR/monitor_$(date +%Y%m%d_%H%M%S).log"
      # 이전 로그가 (MAX_LOG_FILES - 1)개를 넘으면 오래된 것부터 삭제
      ls -1t "$AGENT_LOG_DIR"/monitor_*.log 2>/dev/null \
          | tail -n +"$MAX_LOG_FILES" \
          | xargs -r rm -f --
  }
  rotate_log
    
    
  # ---------- 6) 로그 기록 ----------
  LINE="[$(now)] PID:${PID} CPU:${CPU}% MEM:${MEM}% DISK_USED:${DISK}%"
  if ! echo "$LINE" >> "$LOG_FILE"; then
        fail "로그 파일에 기록할 수 없습니다: $LOG_FILE"
  fi
  echo "$LINE"
  exit 0
    EOF
  q
 
  ```

***

<details>
  <summary id="기타1"> 기능 요구사항 </summary>
  
  1. **기본 보안 및 네트워크 설정**
      * SSH 설정
          * SSH 접속 포트를 `20022`로 변경한다.
          * Root 원격 로그인을 차단한다.
          * 확인 방법(예시)
              * sshd 설정 파일에서 `Port` / `PermitRootLogin` 확인
              * 포트 리슨 상태 확인: `ss -tulnp` 후 sshd 관련 라인 확인
      * 방화벽 설정(택 1)
          * UFW 또는 firewalld 중 하나를 선택해 활성화한다.
          * 인바운드 허용 포트는 `TCP 20022`(SSH), `TCP 15034`(APP)만 허용한다.
          * 확인 방법(예시)
              * UFW 선택 시: `ufw status`
              * firewalld 선택 시: `firewall-cmd --list-all`
  
  2. **계정/그룹/권한 체계(협업 + 최소 권한)**
      * 생성 계정
          * agent-admin (운영/관리, cron 실행자)
          * agent-dev (개발/운영, monitor.sh 작성자)
          * agent-test (QA/테스트)
      * 생성 그룹
          * agent-common: admin, dev, test
          * agent-core: admin, dev
      * 디렉토리 구조(AGENT_HOME 기준)
          * $AGENT_HOME
          * $AGENT_HOME/upload_files
          * $AGENT_HOME/api_keys
          * /var/log/agent-app
      * 접근 권한(핵심 정책)
          * upload_files: group=agent-common, R/W 가능
          * api_keys 및 /var/log/agent-app: group=agent-core ONLY, R/W 가능
      * 확인 방법(예시)
          * `id agent-admin` / `id agent-dev` / `id agent-test`
          * `ls -l` 및 `getfacl`(사용 시)로 소유/권한 확인
  
  3. **애플리케이션 실행 환경 구성(제공 Python 앱)**
      * 환경 변수
          * AGENT_HOME: 예) `/home/agent-admin/agent-app`
          * AGENT_PORT: `15034`
          * AGENT_UPLOAD_DIR: `$AGENT_HOME/upload_files`
          * AGENT_KEY_PATH: `$AGENT_HOME/api_keys/t_secret.key`
          * AGENT_LOG_DIR: `/var/log/agent-app` (미지정 시 기본값이므로 지정 권장)
      * 키 파일 생성
          * 경로: `$AGENT_HOME/api_keys/t_secret.key`
          * 내용: agent_api_key_test (1줄)
      * 앱 실행 및 성공 기준
          * 일반 계정으로 실행한다. (루트 실행 금지)
          * Boot Sequence 5단계가 모두 [OK]로 출력되고, 마지막에 'Agent READY'가 출력되어야 한다.
          * 앱이 `0.0.0.0:15034`로 LISTEN 상태가 되어야 한다.
          * 참고: 앱 종료는 'Ctrl+C'로 수행한다.
  
  4. **시스템 관제 자동화 스크립트(monitor.sh) 구현**
      * 파일 위치/권한 정책
          * 경로: `$AGENT_HOME/bin/monitor.sh`
          * 소유자: agent-dev
          * 그룹: agent-core
          * 권한: 750 (rwxr-x---)
          * cron 실행 계정: agent-admin (agent-admin은 agent-core에 포함되어 실행 가능해야 함)
      * Health Check(실패 시 종료)
          * 프로세스: `agent_app.py`(또는 제공 앱 파일명) 실행 상태를 확인하고, 비정상 시 exit 1
          * 포트: TCP 15034 LISTEN 상태 확인, 비정상 시 exit 1
      * 상태 점검(경고만 출력)
          * 방화벽(UFW 또는 firewalld) 활성화 상태를 점검한다.
          * 비활성 상태면 [WARNING]을 출력하되, 스크립트는 종료하지 않는다.
      * 자원 수집
          * CPU 사용률(%)
          * 메모리 사용률(%)
          * 디스크 사용률(Root partition, Used %)
      * 임계값 경고(경고만 출력)
          * CPU > 20%: [WARNING]
          * MEM > 10%: [WARNING]
          * DISK_USED > 80%: [WARNING]
      * 로그 기록
          * 로그 파일: `/var/log/agent-app/monitor.log`
          * 로그 포맷
              * `[YYYY-MM-DD HH:MM:SS] PID:... CPU:..% MEM:..% DISK_USED:..%`
      * 로그 파일 용량 관리
          * `monitor.log`가 커지면 최대 10MB / 10개 파일을 유지한다. (방법 자유: logrotate 사용 또는 스크립트 로직 구현)
  
  5. **자동 실행(cron) 설정**
      * agent-admin 계정의 crontab으로 `monitor.sh`를 매분 실행되도록 등록한다.
      * 등록 후 1~2분 내 `monitor.log`에 새 라인이 자동으로 누적되는 것을 확인한다.
    
  ---
  **보너스 과제**
  
  1. **보너스 1 – report.sh로 요약 리포트 자동 생성**
      * `monitor.log`를 분석해 CPU/MEM/DISK의 평균/최대/최소와 샘플 수를 콘솔로 출력한다.
      * (선택) 시작/종료 시간을 입력받아 해당 구간의 로그만 분석한다.
    
  2. **보너스 2 – 시간 기반 로그 보존 정책(압축/아카이브/삭제)**
      * 7일 경과 로그 압축
          * 대상: `/var/log/agent-app/*.log` 중 7일 이상 경과 파일
      * 아카이브 이동
          * 경로: `/var/log/monitor/agent-app/archive/`
      * 30일 경과 아카이브 삭제
          * 대상: `/var/log/monitor/agent-app/archive/*.gz` 중 30일 이상 경과 파일
      * (권장) 예외 처리 포함
          * 디렉토리 미존재, 권한 부족, 대상 파일 0개 등에서 "안전하게 종료/경고"하도록 처리

</details>

<details>
  <summary>최종 결과물</summary>
  <img width="1689" height="1200" alt="image" src="https://github.com/user-attachments/assets/7f81acd1-4d3f-4f4f-8d81-587b1515daaf" />

</details>

<details>
  <summary> 과제목표 및 제약사항 </summary>
  <img width="1734" height="581" alt="image" src="https://github.com/user-attachments/assets/c788ec73-1236-4a9b-9ca4-00ec91240260" />

  <img width="1670" height="526" alt="image" src="https://github.com/user-attachments/assets/eef0856e-7cb2-48e7-9a03-0aed3b354102" />

</details>
