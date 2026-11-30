# CP4：CLZ 自訂指令的 Datapath 與控制訊號分析

## 1. 分析假設

以下以常見的單週期 RISC-V datapath 為例，假設把 CLZ 運算整合進既有
ALU 的運算功能，而不是另外建立一條獨立的結果寫回路徑。這是架構分析，
目前專案尚未實作處理器 datapath。

指令格式為 `clz rd, rs1`，使用 custom-0 opcode `0x0B`、`funct3=101`、
`funct7=0000000`，且 `rs2=0`。CLZ 單元只需要 `rs1`；即使 register file
仍讀取 `rs2`，第二個輸入也不參與運算。

## 2. Datapath 路徑

![CLZ 單週期 datapath：資料路徑以藍色箭頭表示，控制訊號以橘色箭頭表示](./figures/clz_datapath.svg)

圖中 `rs2` 虛線表示該欄位不參與 CLZ 運算；橘色箭頭表示 Control Unit
產生的 ALUControl、ResultSrc、RegWrite 與 Branch 控制行為。

執行流程：

1. PC 提供指令位址；Instruction Memory 取出 CLZ 指令，同時 PC+4 路徑提供
   順序執行的下一個 PC。
2. Instruction Decode 解析 opcode、funct3、funct7，以及 `rs1`、`rd` 欄位；
   Control Unit 將相符的欄位組合辨識為 CLZ。
3. Register File 讀取 `rs1` 的 32-bit 值。`rs2` 欄位固定為 x0，但 CLZ 運算
   不使用第二個值。
4. ALU 執行新增的 CLZ 運算，產生 0..32 的結果。
5. Write-back MUX 選擇 ALU/CLZ 結果，並由 Register File 寫入 `rd`；
   若 `rd=x0`，RISC-V register file 會忽略寫入。

## 3. 既有控制訊號與設定

訊號名稱依常見教材 datapath 命名；不同實作可能使用 `ResultSrc` 取代
`MemtoReg`，或採用不同編碼。

| 既有訊號 | CLZ 設定 | 原因 |
|---|---|---|
| `RegWrite` | 1 | 指令要把 CLZ 結果寫入 `rd`。 |
| `ALUSrc` | 0（若此訊號控制 ALU 第二輸入） | 選擇 register operand；`rs2=x0`。CLZ 本身忽略第二輸入。 |
| `MemRead` | 0 | 不讀取資料記憶體。 |
| `MemWrite` | 0 | 不寫入資料記憶體。 |
| `Branch` / `PCSrc` | 0 | CLZ 不改變控制流程，下一個 PC 為 PC+4。 |
| `MemtoReg` / `ResultSrc` | 選 ALU 結果 | 寫回 CLZ 運算結果，而非資料記憶體輸出。 |
| 目的暫存器選擇 | 直接使用 `rd` | R-type 編碼的 `rd` 已指出目的暫存器。 |

`ALUOp` 的確切設定取決於控制器設計：若 ALU control 由 `ALUOp` 與指令欄位
共同解碼，控制器需讓該解碼流程可識別 custom-0；也可以由主控制器直接輸出
專用的 `ALUControl=CLZ` 編碼。

## 4. 是否需要新增控制行為

**需要新增解碼與 ALU 運算控制行為，但不一定需要新增頂層控制訊號或 datapath
元件。** 在本報告採用的「擴充既有 ALU」方案中：

- Control Unit 新增指令辨識條件：`opcode=0x0B`、`funct3=5`、
  `funct7=0`；`rs2` 按規格為 0。
- ALU control 新增一個 CLZ 運算選項，並使 ALU 對 `rs1` 輸入執行前導零計數。
- 既有 `RegWrite` 與 ALU 結果寫回路徑即可完成結果更新；不需新增記憶體控制、
  分支控制或目的暫存器選擇訊號。

若改採獨立 CLZ 單元而不把它整合進 ALU，則需新增 CLZ 單元的選擇/啟用控制，
並讓 write-back MUX 能選到 CLZ 輸出；若原 MUX 沒有這個輸入，也要擴充 MUX。
因此，沿用 ALU 結果路徑可減少新增 datapath 控制與寫回硬體。

## 5. 結論

CLZ 指令的資料路徑為「取指與解碼 → 讀取 `rs1` → ALU 的 CLZ 運算 → 選擇
ALU 結果 → 寫回 `rd`」，PC 則正常更新為 PC+4。它重用既有的暫存器讀取、
ALU 結果寫回與暫存器寫入控制；新增部分主要是 custom 指令解碼和 ALUControl
中的 CLZ 運算選項。
