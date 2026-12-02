# RV32IM 어셈블러

RISC-V 어셈블리 소스(`.s`)를 읽어 CPUlator(`rv32-de10-lite`)에서 실행할 수 있는 raw 바이너리(`.bin`)를 만드는 C 프로그램입니다. 바이너리는 `0x00010000`에 올려 실행합니다.

## 실행

```sh
make                              # read_asm 빌드
./read_asm examples/asm_example1.s   # 현재 폴더에 asm_example1.bin 생성
make test                         # 단위 테스트
```

성공하면 아무것도 출력하지 않고, 오류가 있으면 줄 번호와 함께 메시지를 출력하고 `.bin`을 만들지 않습니다. `make test` 중에 보이는 오류 메시지는 일부러 잘못된 입력을 넣은 테스트에서 나온 것입니다.

CPUlator에서는 Memory 창의 **Load/Save Memory**에서 형식을 **Raw**, 시작 주소를 `0x00010000`으로 두고 `.bin`을 불러온 뒤, `pc`를 `0x00010000`으로 맞추고 실행합니다.

| 파일 | 내용 |
| ---- | ---- |
| `first.s` | `addi` 세 줄짜리 첫 테스트 입력 |
| `examples/baseline.s` | 라벨, 분기, `.text`/`.data`를 함께 쓰는 작은 입력 |
| `examples/asm_example1~4.s` | 배포 예제 4개 (산술식과 `mret`을 바꾼 버전) |
| `examples/expanded/` | 산술식을 바꾸기 전의 비교용 사본 |
| `asm_example1~4.bin` | 예제를 어셈블한 결과 |

## 구현 범위

- 명령: RV32I, M 확장, CSR 명령 6개. 과제의 56개 중 `ecall`, `ebreak`, `fence`, `mret`, `wfi`를 뺀 51개
- 가상 명령: `li`, `la`, `mv`, `nop`, `not`, `neg`, `j`, `jr`, `jal label`, `call`, `ret`, `beqz`, `bnez`, `bgt`/`ble`/`bgtu`/`bleu`, `csrr`/`csrw`/`csrsi`/`csrci` 등
- 지시어: `.text`, `.data`, `.bss`, `.globl`/`.global`, `.equ`, `.byte`, `.half`, `.word`, `.ascii`, `.asciz`, `.space`, `.align`
- 미리 정의된 심볼: `TEXT_START`, `_data_start`, `_bss_start`, `_bss_end`, `_stack_top`
- 하지 않은 것: 산술식(`1 << 16` 등), `.lst` 출력(선택 사항), 위 시스템 명령 5개

배포 예제는 산술식을 계산한 상수로, `mret`을 `.word 0x30200073`으로 바꿔서 어셈블했습니다(교수님이 허용한 범위). 네 예제 모두 바이너리가 생성되고, CPUlator로 어셈블한 결과와 기계어가 같습니다. 자세한 내용은 [검증 결과](docs/RESULTS.md#배포-예제)에 있습니다.

## 구조

어셈블은 두 번에 나눠 진행합니다. 먼저 전체 파일을 훑어 `.equ` 값, 섹션 크기, 라벨 주소를 정하고(`collect_layout()`), 그다음 줄마다 명령을 해석해 32비트 워드로 만들어 씁니다. `.data`와 `.bss`는 각각 앞 섹션 끝을 16바이트 경계로 올린 곳에서 시작합니다.

| 파일 | 역할 |
| ---- | ---- |
| `main.c`, `src/layout.*` | 파일 처리, 라벨 주소 계산, 섹션 배치 |
| `src/parse.*`, `src/operands.h`, `src/values.*` | 줄 나누기, 피연산자와 숫자 해석 |
| `src/*_table.h`, `src/format_finder.c`, `src/register_helper.c` | 명령·레지스터·지시어·CSR 표와 조회 |
| `src/pseudo.c`, `src/pseudo_table.h` | 가상 명령을 실제 명령으로 바꾸기 |
| `src/encode.*`, `src/directives.*`, `src/output.*` | 명령 인코딩, 데이터 생성, 파일 쓰기 |
| `tests/unit.c` | 단위 테스트 |

## 문서

- [구현 과정과 오류 수정](docs/PROCESS.md)
- [검증 방법과 결과](docs/RESULTS.md)
- [AI 사용 범위와 프롬프트](docs/AI_PROMPTS.md): ChatGPT에 보낸 질문과 답변 화면

## 파일 구조

```text
.
├── docs
│   ├── evidence
│   │   ├── chatgpt-01-answer.png
│   │   ├── chatgpt-01.png
│   │   ├── chatgpt-02-answer.png
│   │   ├── chatgpt-02.png
│   │   ├── chatgpt-03-answer.png
│   │   ├── chatgpt-03.png
│   │   ├── chatgpt-04-answer.png
│   │   ├── chatgpt-04.png
│   │   ├── chatgpt-05-answer.png
│   │   ├── chatgpt-05.png
│   │   ├── chatgpt-06-answer.png
│   │   ├── chatgpt-06.png
│   │   ├── example1-debug-answer.png
│   │   ├── example1-debug.png
│   │   ├── example4-debug-01.png
│   │   ├── example4-debug-02.png
│   │   ├── example4-debug-03.png
│   │   └── example4-debug-04.png
│   ├── AI_PROMPTS.md
│   ├── PROCESS.md
│   └── RESULTS.md
├── examples
│   ├── expanded
│   │   ├── asm_example1.s
│   │   ├── asm_example2.s
│   │   ├── asm_example3.s
│   │   └── asm_example4.s
│   ├── asm_example1.s
│   ├── asm_example2.s
│   ├── asm_example3.s
│   ├── asm_example4.s
│   └── baseline.s
├── src
│   ├── csr_table.h
│   ├── directive_table.h
│   ├── directives.c
│   ├── directives.h
│   ├── encode.c
│   ├── encode.h
│   ├── format.h
│   ├── format_finder.c
│   ├── instruction_table.h
│   ├── layout.c
│   ├── layout.h
│   ├── operands.h
│   ├── output.c
│   ├── output.h
│   ├── parse.c
│   ├── parse.h
│   ├── pseudo.c
│   ├── pseudo.h
│   ├── pseudo_table.h
│   ├── register_helper.c
│   ├── register_helper.h
│   ├── register_table.h
│   ├── values.c
│   └── values.h
├── tests
│   └── unit.c
├── Makefile
├── README.md
├── first.s
└── main.c
```
