<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">마이크로서비스 아키텍처 (MSA)</h1>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">마이크로서비스 아키텍처(MSA)는 애플리케이션을 작고, 느슨하게 결합되고, 독립적으로 배포 가능한 서비스 모음으로 구성하는 소프트웨어 개발 접근 방식이다. 각 서비스는 특정 비즈니스 기능에 해당하며, 잘 정의된 API를 통해 다른 서비스와 통신한다.</p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>         ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
</span></span><span>         │ Client Request │   │ Client Request │   │ Client Request │
</span><span>         └───────┬────────┘   └───────┬────────┘   └───────┬────────┘
</span><span>                 │                    │                    │
</span><span>                 ▼                    ▼                    ▼
</span><span>     ┌───────────────────────────────────────────────────────────┐
</span><span>     │                        API Gateway                        │
</span><span>     └─────┬─────────────┬─────────────┬─────────────┬───────────┘
</span><span>           │             │             │             │
</span><span>           ▼             ▼             ▼             ▼
</span><span>     ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
</span><span>     │  Service  │ │  Service  │ │  Service  │ │  Service  │
</span><span>     │ Component │ │ Component │ │ Component │ │ Component │
</span><span>     │           │ │           │ │           │ │           │
</span><span>     │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │
</span><span>     │ │ Base  │ │ │ │ Base  │ │ │ │ Base  │ │ │ │ Base  │ │
</span><span>     │ │Service│ │ │ │Service│ │ │ │Service│ │ │ │Service│ │
</span><span>     │ └───────┘ │ │ └───────┘ │ │ └───────┘ │ │ └───────┘ │
</span><span>     │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │
</span><span>     │ │  APIs │ │ │ │  APIs │ │ │ │  APIs │ │ │ │  APIs │ │
</span><span>     │ └───────┘ │ │ └───────┘ │ │ └───────┘ │ │ └───────┘ │
</span><span>     │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │ │ ┌───────┐ │
</span><span>     │ │Modules│ │ │ │Modules│ │ │ │Modules│ │ │ │Modules│ │
</span><span>     │ └───────┘ │ │ └───────┘ │ │ └───────┘ │ │ └───────┘ │
</span><span>     └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
</span><span>           │             │             │             │
</span><span>           ▼             ▼             ▼             ▼
</span><span>       ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
</span><span>       │ DB A │      │ DB B │      │ DB C │      │ DB D │
</span><span>       └──────┘      └──────┘      └──────┘      └──────┘
</span><span>      Service A     Service B     Service C     Service D</span></code></pre></div></div>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">MSA 주요 특징</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">단일 책임</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">각 마이크로서비스는 단일 기능 또는 소규모 관련 기능 집합을 수행하도록 설계된다. 이러한 모듈성을 통해 더욱 집중적이고 효율적인 개발이 가능하다.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">독립적 배포</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">마이크로서비스는 독립적으로 개발, 배포 및 확장될 수 있다. 한 서비스의 업데이트나 변경 사항이 다른 서비스에 영향을 미치지 않는다.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">분산형 데이터 관리</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">각 마이크로서비스는 자체 데이터베이스 또는 데이터 스토리지를 관리한다. 이를 통해 단일 중앙 집중식 데이터베이스의 병목 현상을 방지하고, 보다 유연하고 확장 가능한 데이터 관리가 가능하다.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Technology Agnostic</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">API를 통해 서로 통신할 수 있는 한, 다양한 프로그래밍 언어·프레임워크·기술을 사용하여 각 마이크로서비스를 개발할 수 있다.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">서비스 간 통신</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">HTTP/REST, gRPC, 메시징 큐 등 경량 프로토콜을 사용하여 네트워크를 통해 서로 통신한다.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">확장성</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">개별 마이크로서비스는 수요에 따라 독립적으로 확장할 수 있어, 보다 효율적인 리소스 사용과 성능 관리가 가능하다.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Monolithic 설계와의 비교</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Monolithic(모놀리식) 설계는 애플리케이션의 모든 구성 요소와 기능이 긴밀하게 통합되어 <strong>단일 단위로 실행</strong>되는 소프트웨어 아키텍처이다.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Monolithic Architecture</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>              ┌──────────┐
</span></span><span>              │    UI    │
</span><span>              └────┬─────┘
</span><span>                   │
</span><span>                   ▼
</span><span>            ┌────────────┐
</span><span>            │  Business  │
</span><span>            │   Logic    │
</span><span>            └──────┬─────┘
</span><span>                   │
</span><span>                   ▼
</span><span>            ┌────────────┐
</span><span>            │Data Access │
</span><span>            │   Layer    │
</span><span>            └──────┬─────┘
</span><span>                   │
</span><span>                   ▼
</span><span>              ┌────────┐
</span><span>              │Database│
</span><span>              └────────┘</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Microservice Architecture</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>                        ┌──────────┐
</span></span><span>                        │    UI    │
</span><span>                        └────┬─────┘
</span><span>                             │
</span><span>                             ▼
</span><span>                      ┌────────────┐
</span><span>                      │   Gateway  │
</span><span>                      └──┬───┬──┬──┘
</span><span>                ┌────────┘   │  └────────┐
</span><span>                ▼            ▼           ▼
</span><span>          ┌──────────┐ ┌──────────┐ ┌──────────┐
</span><span>          │  Micro   │ │  Micro   │ │  Micro   │
</span><span>          │service A │ │service B │ │service C │
</span><span>          └────┬─────┘ └────┬─────┘ └────┬─────┘
</span><span>               │            │            │
</span><span>               ▼            ▼            ▼
</span><span>           ┌──────┐     ┌──────┐     ┌──────┐
</span><span>           │  DB  │     │  DB  │     │  DB  │
</span><span>           └──────┘     └──────┘     └──────┘</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">대표적인 웹 기반 애플리케이션은 다음 3계층으로 구성된다.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
계층 | 설명
-- | --
Presentation | 사용자 인터페이스 (UI)
Application | 비즈니스 로직 및 백엔드
Data | 데이터베이스 및 스토리지

</div><!--EndFragment-->
</body>
</html>