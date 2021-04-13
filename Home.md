2021. 4.12. 회의

- background 보강 필요 (limitation 등)
- latex 파일 쪼개기 필요 (target 컨퍼런스/저널 선택해서 template도 설정) 

- iCFT의 존재만으로도 대형 바이너리에서는 attacker가 function reordering을 수행할 수 없음 ==> iCFT 있는 function 탐색 불필요
- 대신, function의 uniqueness를 보장할 수 없음. 중복인 function이 있는지 미리 확인하고 reordering에서 배제하는 등 단계 필요
- symbol table이 없는 상태로 function identification이 필요함 ==> 코드 변조가 없다고 가정하고 master binary와 비교해서 확인 (코드 변조는 certificate으로 막는다고 가정)
- binary size, number of functions 등은 CCR paper Table 2 참고 (evaluation 및 testing도 추후 해당 binary 리스트를 이용해도 좋음)
- 우선, CCR을 CC 등에 설정해서 바이너리 컴파일 테스트 진행 (make, makefile)
- 리눅스 binutils, putty 등을 이용해 우선 테스트 진행


* Background
  - Watermarking property 
  - Watermakring attacks
  - Existing work (limitations)
  - Positioning of our work
- Why iCFT? Not needed
- Assumption too strong?
  - Master binary should not be leaked
  - Hard to statically instrument a binary that breaks watermarking info
  - TTP 
- Reordering itself --> Signature
  - 58 functions -> 58! can be represented with 256 bits
- Watermarking info
  - Msg + MAC (protocol)
- Evaluation
  - Experiment (multiple Cs)
  - Sampling small code to large code
  - watermarking info embeded and extraction
- Digital signature w/ certificate to protect a binary from forging

