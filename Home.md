## 2021. 5. 9. 회의

- Assumptions
  - master binary 유출되면 안된다? --> practical하다고 보여짐 (이정도 가정은 필요)
  - TTP --> TTP가 있는 것 자체는 가능함 
    - discussion에 concern 정도로 추가. (너무 복잡해지므로 threat model에서까지 malicious seller를 고려하지는 않아도 될 것)
    - Threat model의 한정 필요
- Resiliency: 자료를 찾아보며 새로 define할 수도 있음. 우리와 다른 watermarking method와 비교해서 강력함을 보여주는 것도 유의미할 것. 
- indirect CFT: Egalito 등 binary recompile이 가능하므로 rearrange가 어렵다는 주장은 근거가 약함 
  - 어디를 rearrange 해야할 지 모른다고 주장하는 것이 나음
  - PIC binary에 대해서는 rearrange 등이 문제가 없고, 나머지는 overhead가 큰 것
- Watermark Embedding
  - Function의 uniqueness와 constraints(tail call 등)을 고려해 usable function 선택
- Watermark extraction
  - function recognition: instruction 수, basic block 수, unique function의 이용으로 candidates를 최소화할 수 있을 것
  - 공격을 당하지 않은 상황에서는 deterministic하게 function을 찾고, 공격을 당한 일부 상황에 대해서만 clustering 기법을 이용
- Evaluation
  - 하나의 watermark value로 multiple binary 결과 보여주는 table
  - watermark value를 바꾸며 single~multiple binary에 대해 결과가 동일함을 보여주는 table 
    - 모든 바이너리에 대해 보여주면 좋고, 너무 많으면 대표적인 일부에 대해..
    - watermark value는 sampling. Value가 달라도 protection이나 overhead 등이 달라지는지 보여줄 것
- 58개의 function 3번?
  - 3번이 최적인지에 대해 고민 필요 --> 더 많이 하면 watermark 자체를 extraction하는 것은 정확해질 수도 있지만, unused function의 random distribution이 감소

## 2021. 4.12. 회의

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
  - Watermarking attacks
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
  - watermarking info embedded and extraction
- Digital signature w/ certificate to protect a binary from forging

