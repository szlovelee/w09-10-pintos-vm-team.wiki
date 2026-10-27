[GitBook:Introduction](https://casys-kaist.github.io/pintos-kaist/project3/introduction.html)

<ul>
<li>현재 실행할 수 있는 프로그램의 개수와 크기는 <strong>머신의 메모리 크기에 제약</strong>을 받음</li>
<li><code>TODO</code> : remove that limitation by building <strong>an illusion of infinite memory</strong><br>
</ul>
<h2>Background</h2>
<h3>Source Files</h3>

<ul>
<li>vm/vm.c : 가상 메모리에 대한 일반적인 인터페이스 제공.
<ul>
<li>
<p>헤더 파일 : vm_type에 대한 정의 포함. (VM_PAGE_CACHE는 현재 단계에서 무시)</p>
</li>
<li>
<p>spt 구현이 여기에 포함되어야 함</p>

vm_type | 메모리에서 내보낼 때 | 다시 필요할 때
-- | -- | --
VM_ANON | swap 영역에 내용 저장 | swap 영역에서 다시 읽음
VM_FILE | 변경됐다면 매핑된 파일에 반영 | 해당 파일에서 읽음


</li>
</ul>
</li>
<li>vm/uninit.c
<ul>
<li>미초기화 페이지 관련 동작들 정의</li>
<li>모든 페이지는 미초기화 페이지로 시작 → 익명 페이지 혹은 file-backed 페이지로 전환</li>
</ul>
</li>
<li>vm/anon.c
<ul>
<li>익명 페이지 관련 동작들 정의</li>
</ul>
</li>
<li>vm/file.c
<ul>
<li>file-backed pgaes에 대한 동작 정의</li>
</ul>
</li>
<li>devices/block.c
<ul>
<li>sector-based read &amp; write access to block device</li>
<li>스왑 파티션을 블록 디바이스로서 접근할 때 필요</li>
<li>블록 디바이스 : 데이터를 일정한 크기의 블록 단위로 읽고 쓰는 장치<br>
</ul>
</li>
</ul>
<h3>Memory Terminology</h3>
<p><code>Pages</code> : 가상 페이지. 가상 메모리의 연속된 공간 (PGSIZE = 4096 bytes)</p>
<ul>
<li>페이지는 ‘페이지 정렬(page-aligned)’되어 있어야 한다
<ul>
<li>PGSIZE로 나뉘어지는 가상 주소에서 시작</li>
</ul>
</li>
<li>PGSIZE = $2^{12}$
<ul>
<li>64개 비트 중 하위 12개는 ‘페이지 단위’와 관련 없음</li>
<li>하위 12 비트는 페이지 내 offset을 나타냄</li>
</ul>
</li>
<li>4-level page table
<ul>
<li>Page-Map Level-4 Offset (9 bits)</li>
<li>Page-Directory Pointer (9 bits)</li>
<li>Page-Directory Offset (9 bits)</li>
<li>Page-Table Offset (9 bits)</li>
<li>Page Offset (12 bits)</li>
</ul>
</li>
<li>User pages
<ul>
<li>KERN_BASE 이하의 가상 주소.</li>
<li>각 프로세스가 독립적인 사용자 페이지들을 가짐.</li>
<li>사용자는 사용자 페이지만 접근 가능</li>
</ul>
</li>
<li>Kernel pages
<ul>
<li>스레드나 프로세스와 무관하게 동일한 위치를 가짐. (global)</li>
<li>커널은 커널 페이지와 사용자 페이지 모두 접근 가능.<br>
</ul>
</li>
</ul>
<p><code>Frames</code> : 물리 프레임 혹은 페이지 프레임. 물리 메모리의 연속된 공간</p>
<ul>
<li>
<p>페이지 사이즈와 동일하며, 페이지 정렬되어 있음</p>
</li>
<li>
<p>64비트 물리 주소 → frame number + offset</p>
<pre><code class="language-c">                          12 11         0
    +-----------------------+-----------+
    |      Frame Number     |   Offset  |
    +-----------------------+-----------+
              Physical Address
</code></pre>
</li>
<li>
<p>물리 주소에 대한 접근</p>
<ul>
<li>x86-64는 특정 물리 주소의 메모리에 접근하는 방식을 제공하지 않음.</li>
<li>핀토스에서는 커널 가상 주소를 물리 메모리에 직접적으로 매핑하여 물리 주소 접근 가능.</li>
<li>커널의 가상 메모리 첫 페이지가 첫 번째 물리 프레임에 매핑되어 있고, 그 이후 페이지들도 순서대로 매핑되어 있음.<br>
</ul>
</li>
</ul>
<p><code>Page Tables</code> : 가상 주소를 물리 주소로 변환하기 위해 CPU가 사용하는 자료 구조</p>
<ul>
<li>변환 : 페이지 → 프레임</li>
<li>페이지 테이블 형식은 x86-64 아키텍처에 의해 지정됨</li>
<li>page table 관리 코드는 threads/mmu.c에 있음</li>
<li>가상 주소에서 물리 주소로의 변환
<ul>
<li>하위 12비트는 유지됨 (페이지에서의 offset과 프레임에서의 offset이 동일)</li>
<li>페이지 번호를 나타내는 상위 비트들이 프레임 번호를 나타내도록 번역됨<br>
</ul>
</li>
</ul>
<p><code>Swap Slots</code> : 스왑 파티션 안에서 페이지 하나의 크기를 차지하는 디스크 공간</p>
<ul>
<li>스왑 슬롯들의 배치에 대한 하드웨어적 제약이 프레임의 제약보다 유연하다. (정렬 조건이 하드웨어 수준에서 정해져있지 않음)
<ul>
<li>메모리는 하드웨어적 제약이 있음</li>
</ul>
</li>
<li>하지만 스왑 슬롯은 페이지 정렬되어야 함.
<ul>
<li>이게 편함. 따르지 않을 이유가 없음.</li>
<li>CPU가 주소를 변환할 때 페이지 안의 오프셋은 그대로 유지할 수 있게 됨.<br>
</ul>
</li>
</ul>
<h2>Resource Management Overview</h2>
<blockquote>
<p>다음의 자료 구조를 설계하고 구현해야 함</p>
</blockquote>
<p><strong>Supplemental Page Table</strong></p>
<ul>
<li>페이지 폴트 핸들링을 가능하게 함.<br>
</ul>
<p><strong>Frame Table</strong></p>
<ul>
<li>물리 프레임의 축출(퇴거)를 쉽게 구현할 수 있도록 해줌.<br>
</ul>
<p><strong>Swap Table</strong></p>
<ul>
<li>스왑 슬롯들의 사용을 추적함<br>
</ul>
<h3>Choices of implementation (Performance perspective)</h3>
<p><code>Array</code></p>
<ul>
<li>장 : 가장 단순한 접근법</li>
<li>단 : 밀도 낮은 배열은 메모리 낭비를 초래함<br>
</ul>
<p><code>List</code></p>
<ul>
<li>장 : 단순한 접근법</li>
<li>단 : 특정 위치를 찾기 위해 긴 리스트를 순회하는 것은 시간 낭비를 초래함<br>
</ul>
<p><code>Bitmap</code></p>
<ul>
<li>비트 단위의 배열</li>
<li>메모리 효율 좋음</li>
<li>현재 구현되어 있는 비트맵은 고정된 크기임<br>
</ul>
<p><code>Hash table</code></p>
<ul>
<li>요소 삽입과 삭제가 효율적<br>
</ul>
<h2>Supplemental Page Table</h2>
<p>SPT : 각 페이지에 대해 추가적인 데이터로 페이지 테이블을 보충 (page table이라 부르기도 함)</p>
<ul>
<li>필요성 : 페이지테이블 구조의 한계</li>
<li>목적
<ul>
<li>페이지 폴트 발생 시, 커널이 spt를 통해 어떤 데이터가 페이지에 존재해야 하는지 확인</li>
<li>프로세스 종료 시, 어떤 리소스들을 해제할지 결정하기 위해 커널이 spt를 확인<br>
</ul>
</li>
</ul>
<p><strong>spt 구성</strong></p>
<ul>
<li>두 가지 기본적인 접근법
<ul>
<li>세그먼트 : consecutive group of pages (mmaped file이나 실행파일을 담는 메모리 영역)</li>
<li>페이지 : 페이지 단위로 관리</li>
</ul>
</li>
<li>다른 방법
<ul>
<li>페이지 테이블 자체를 활용하는 방법 (pintos page table 구현을 수정해야 함)</li>
<li>advanced students only<br>
</ul>
</li>
</ul>
<p><strong>Handling page fault</strong></p>
<ul>
<li>spt의 주된 소비자 → page fault handler</li>
<li>기존 구현 : page fault → 버그로 취급</li>
<li>변경 필요 : page fault → 페이지가 file 혹은 swap slot으로부터 불러와져야 함을 의미할 수 있음
<ul>
<li>page_fault() → vm_try_handle_fault()<br>
</ul>
</li>
</ul>
<p><strong>page fault handler의 기대 동작</strong></p>
<ol>
<li>spt에서 fault난 페이지 찾기
<ul>
<li>만약 참조가 유효하다면, spt를 활용해서 해당 페이지에 담겨야 할 데이터를 찾음 (file system 혹은 swap slot 혹은 all-zero page)</li>
<li>공유를 구현한다면(Copy-on-Write 등), 페이지의 데이터가 이미 page frame에 존재할 수 있음 (page table에는 없는 상태)</li>
<li>잘못된 접근 → 프로세스 종료, 모든 리소스 해제
<ul>
<li>만약 사용자 프로세스가 접근하려는 주소에서 데이터를 기대하면 안 되는 경우</li>
<li>커널 가상 주소일 경우</li>
<li>읽기 전용 페이지에 쓰기를 시도하는 경우</li>
</ul>
</li>
</ul>
</li>
<li>페이지를 저장하기 위한 프레임 획득
<ul>
<li>만약 고유를 구현한다면, 이미 프레임은 존재하는 상황</li>
</ul>
</li>
<li>데이터를 프레임으로 가져오기
<ul>
<li>파일 시스템이나 swap 슬롯으로부터 읽어오기</li>
<li>0으로 채우기</li>
</ul>
</li>
<li>pte가 해당 물리 페이지를 가리키도록 하기. (threads/mmu.c의 함수 활용)<br>
</ol>
<h2>Frame Table</h2>
<p>Frame Table : 각 프레임에 대한 엔트리를 보관. (엔트리 = 페이지를 가리키는 포인터 + 기타 데이터)</p>
<ul>
<li>역할 : eviction 정책을 쉽게 구현할 수 있도록 해줌
<ul>
<li>미사용 프레임 획득 → 사용 가능한 프레임 없을 경우 evict</li>
<li>swap으로 evict 해야하는데 swap이 다 찬 경우, 커널 Panic</li>
</ul>
</li>
<li>사용자의 프레임 획득 : palloc_get_page(PAL_USER)
<ul>
<li>PAL_USER → 커널 풀이 아닌 사용자 풀에서 프레임 획득</li>
<li>palloc을 수정할 때, 커널 풀과 사용자 풀의 구분이 유지되도록 할 것<br>
</ul>
</li>
</ul>
<p><strong>The process of eviction</strong></p>
<ol>
<li>evict 대상 프레임 선정 (page replacement algorithm)
<ul>
<li>accessed &amp; dirty bits 사용 (page table에 있음)</li>
</ul>
</li>
<li>해당 프레임에 대한 참조를 관련 페이지 테이블에서 제거
<ul>
<li>공유 미구현 시, 특정 시점에 오직 한 개의 페이지만 한 프레임을 참조해야 함.</li>
</ul>
</li>
<li>필요하다면, 파일 시스템이나 스왑에 페이지 내용을 작성</li>
<li>내용이 제거된 프레임은 다른 페이지를 담기 위해 사용<br>
</ol>
<p><strong>Accessed and Dirty Bits</strong></p>
<ul>
<li>PTE에 두 개의 비트 존재 (<strong>accessed</strong>, <strong>dirty</strong>) → 하드웨어적으로 비트 표시 지원
<ul>
<li>어떤 페이지에 읽기가 일어나면, CPU는 accessed bit를 1로 설정</li>
<li>어떤 페이지에 쓰기가 일어나면 CPU는 dirty bit를 1로 설정</li>
<li>CPU는 해당 비트들을 0로 작성하지 않음</li>
<li>OS는 해당 비트들을 0으로 작성할 수 있음</li>
</ul>
</li>
<li><strong>aliases</strong> : 동일한 프레임을 참조하는 두 개 이상의 페이지들
<ul>
<li>aliased 프레임이 accessed되면, <em>하나의 PTE에만 비트가 업데이트 됨</em></li>
<li>모든 가상 페이지들은 커널 가상 페이지와 aliased된 상태임. (동일한 물리 페이지를 바라봄)<br>
</ul>
</li>
</ul>
<h2>Swap Table</h2>
<p><code>Swap Table</code> : 사용 중이거나 가용한 swap slot들을 추적함</p>
<ul>
<li>미사용 스왑 슬롯을 골라낼 수 있어야 함. (페이지를 프레임에서 swap partition으로 evict하기 위함)</li>
<li>페이지가 다시 읽어져오면 스왑 슬롯을 해제할 수 있어야 함</li>
<li>스왑된 페이지가 속한 프로세스가 종료되면 스왑 슬롯을 해제할 수 있어야 함</li>
<li>스왑 슬롯들은 지연 할당 되어야 함
<ul>
<li>지연 : eviction이 실제로 요구될 때 할당</li>
<li>프로세스 시작 시에, 실행 파일로부터 데이터 페이지들을 읽어서 바로 스왑 영역에 작성하는 것은 지연 할당이 아님</li>
<li>스왑 슬롯들은 특정한 페이지를 저장하기 위해 예약되어서는 안 됨<br>
</ul>
</li>
</ul>
<h2>Memory Mapped Files</h2>
<p><code>Memory Mapped Files</code></p>
<ul>
<li>파일 시스템은 주로 read &amp; write 시스템 콜로 접근됨</li>
<li>두 번째 인터페이스는 파일을 가상 메모리에 “매핑”하는 것 (mmap 시스템 콜)</li>
<li>프로그램은 메모리 관련된 명령어를 파일의 데이터에 직접 수행할 수 있음</li>
<li>파일을 오픈 → mmap → 포인터로 데이터 접근 → unmap</li>
<li>mmap 파일들이 어떤 가장 수조를 사용했는지 추적 가능해야 함.<br>
</ul>
<!-- notionvc: 075c5e93-e641-4528-9be3-e1f6cb93b3a9 -->