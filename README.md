<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>모시온 MOSI:ON | 홍현정 한지공예연구소</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cormorant Garamond, Noto Serif KR, Gowun Batang, Noto Sans KR -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400&family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@300;400;500;600;700&family=Noto+Serif+KR:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Noto Serif KR"', '"Gowun Batang"', 'serif'],
            display: ['"Cormorant Garamond"', '"Noto Serif KR"', 'serif'],
            sans: ['"Noto Sans KR"', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
          },
          colors: {
            hanji: {
              bg: '#FAF7F2',
              card: '#FFFFFF',
              soft: '#F3EFEA',
              border: '#E3DDD2',
            },
            ink: {
              dark: '#24201C',
              muted: '#59534B',
              light: '#8A8277',
            },
            camellia: {
              DEFAULT: '#B83B3B',
              soft: '#FBF1F1',
              dark: '#962D2D',
            },
            brass: {
              DEFAULT: '#A6834E',
              light: '#C9AA78',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* 따뜻한 한지 결 느낌의 배경 */
    body {
      background-color: #FAF7F2;
      color: #24201C;
      font-family: 'Noto Sans KR', sans-serif;
      background-image: radial-gradient(#E3DDD2 0.55px, transparent 0.55px);
      background-size: 26px 26px;
    }

    /* 커스텀 스크롤바 */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #FAF7F2;
    }
    ::-webkit-scrollbar-thumb {
      background: #D4CCC0;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #A6834E;
    }
  </style>
</head>
<body class="antialiased selection:bg-camellia/15 selection:text-ink-dark">

  <!-- 1. 상단 고정 네비게이션 바 -->
  <header class="sticky top-0 z-40 bg-hanji-bg/92 backdrop-blur-md border-b border-hanji-border">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
      <a href="#top" class="flex items-center gap-2.5 group">
        <span class="w-2 h-2 rounded-full bg-camellia group-hover:scale-125 transition-transform"></span>
        <span class="font-display text-lg sm:text-xl font-semibold tracking-wider text-ink-dark">
          MOSI:ON <span class="text-hanji-border font-light mx-1">|</span> <span class="font-serif text-base sm:text-lg font-medium">모시온</span>
        </span>
      </a>
      <nav class="flex items-center gap-3 sm:gap-6 text-xs sm:text-sm font-medium text-ink-muted">
        <a href="#story" class="hidden sm:inline hover:text-ink-dark transition-colors">공통 브랜드 스토리</a>
        <a href="#catalog" class="px-4 py-2 rounded-full bg-ink-dark text-white hover:bg-camellia transition-colors shadow-sm">
          상품설명 바로가기
        </a>
      </nav>
    </div>
  </header>

  <!-- 2. 히어로(인트로) 섹션 -->
  <section id="top" class="relative pt-14 pb-16 sm:pt-24 sm:pb-24 px-4 sm:px-6">
    <div class="max-w-4xl mx-auto text-center">
      <p class="text-xs sm:text-sm tracking-[0.26em] text-brass font-medium uppercase mb-4">
        KOREAN TRADITIONAL CRAFT · 홍현정 한지공예연구소
      </p>
      
      <h1 class="font-serif text-4xl sm:text-6xl font-semibold tracking-tight text-ink-dark mb-4">
        모시온 <span class="font-display font-normal text-brass">MOSI:ON</span>
      </h1>

      <div class="w-12 h-[1px] bg-camellia/50 mx-auto my-7"></div>

      <blockquote class="font-serif text-xl sm:text-3xl text-ink-dark font-normal leading-relaxed mb-6">
        “ 바람이 머무는 순간 모시가 풍경이 됩니다.”
      </blockquote>

      <p class="text-sm sm:text-base text-ink-muted max-w-xl mx-auto leading-relaxed mb-10">
        천연 모시의 섬세한 결, 단아한 전통 국화매듭, 부산의 정취를 담은 동백꽃 참과 은은한 구리 종의 울림을 한눈에 만나보세요.
      </p>

      <!-- 상품설명 바로가기 메인 CTA 버튼 -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-3 sm:gap-4">
        <a href="#catalog" 
           class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-2xl bg-ink-dark text-white font-medium text-base shadow-lg shadow-ink-dark/10 hover:bg-camellia transition-all duration-300 transform hover:-translate-y-0.5">
          <span>상품설명 바로가기 ↓</span>
        </a>
        <a href="#story" 
           class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-4 rounded-2xl bg-white border border-hanji-border text-ink-dark font-medium text-sm sm:text-base hover:border-brass transition-colors">
          모시온 소개 읽기
        </a>
      </div>
    </div>
  </section>

  <!-- 3. 브랜드 및 전 상품 공통 설명 섹션 -->
  <section id="story" class="py-10 sm:py-14 px-4 sm:px-6">
    <div class="max-w-4xl mx-auto">
      <div class="bg-white rounded-3xl border border-hanji-border p-7 sm:p-12 shadow-sm relative overflow-hidden">
        <!-- 우측 상단 장식 포인트 -->
        <div class="absolute top-0 right-0 w-32 h-32 bg-hanji-soft rounded-bl-[4.5rem] -z-0 opacity-75"></div>
        
        <div class="relative z-10">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-6 pb-5 border-b border-hanji-border">
            <div>
              <span class="inline-block px-3 py-1 rounded-full bg-camellia-soft text-camellia text-xs font-medium mb-2">
                모시온 전 품목 공통 안내
              </span>
              <h2 class="font-serif text-xl sm:text-2xl font-semibold text-ink-dark">
                모시온 MOSI:ON <span class="font-display text-xs sm:text-sm font-normal text-ink-light tracking-widest ml-1.5">KOREAN TRADITIONAL CRAFT</span>
              </h2>
            </div>
            <span class="text-xs text-ink-light">홍현정 한지공예연구소</span>
          </div>

          <!-- 공통 상품 설명 원문 -->
          <div class="space-y-5 text-sm sm:text-base text-ink-dark leading-[1.95] font-normal">
            <p>
              전통한지와 모시의 결에 매료되어 걸어온 20여년<br class="hidden sm:inline" />
              <strong class="font-semibold text-ink-dark">홍현정 한지공예연구소</strong>는 한지,모시,옻칠의 천연소재로<br class="hidden sm:inline" />
              일상의 품격을 높여주는 오브제를 빚습니다.
            </p>
            <p>
              <strong class="font-semibold text-brass">MOSI:ON</strong>은<br class="hidden sm:inline" />
              모시를 소재로 만든 연구소 오브제의 새로운 이름으로<br class="hidden sm:inline" />
              자연의 결, 한국의 선, 그리고 바람의 울림, <span class="text-camellia font-medium">동백꽃 참</span>을 더해 부산의 추억을 선사하며<br class="hidden sm:inline" />
              바람에 흔들리는 자연스러운 움직임과 은은한 울림으로<br class="hidden sm:inline" />
              전통의 아름다움을 현대적인 감각으로 이어갑니다.
            </p>
          </div>

          <div class="mt-8 pt-6 border-t border-hanji-border/80 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <p class="font-serif text-base sm:text-lg text-ink-dark font-medium">
              “ 바람이 머무는 순간 모시가 풍경이 됩니다.”
            </p>
            <div class="flex flex-wrap gap-2 text-xs text-ink-muted">
              <span class="px-2.5 py-1 rounded-lg bg-hanji-soft">#천연모시</span>
              <span class="px-2.5 py-1 rounded-lg bg-hanji-soft">#전통국화매듭</span>
              <span class="px-2.5 py-1 rounded-lg bg-camellia-soft text-camellia">#부산동백꽃참</span>
              <span class="px-2.5 py-1 rounded-lg bg-hanji-soft">#구리종</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 4. 상품 안내 및 가격표 섹션 -->
  <section id="catalog" class="py-12 sm:py-16 px-4 sm:px-6">
    <div class="max-w-5xl mx-auto">
      
      <!-- 섹션 타이틀 -->
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">
        <div>
          <p class="font-display text-xs sm:text-sm tracking-[0.22em] text-brass font-semibold uppercase mb-1">
            PRODUCT CATALOG & PRICE GUIDE
          </p>
          <h2 class="font-serif text-2xl sm:text-3xl font-semibold text-ink-dark">
            상품 안내 및 가격표 <span class="font-display font-normal text-lg sm:text-xl text-ink-light ml-1">(Product Catalog)</span>
          </h2>
          <p class="text-xs sm:text-sm text-ink-muted mt-1.5">
            원하시는 상품을 클릭하시면 큰 사진과 상세 구성을 자세히 보실 수 있습니다.
          </p>
        </div>

        <!-- 보기 방식 전환 탭 -->
        <div class="inline-flex p-1 rounded-2xl bg-hanji-soft border border-hanji-border self-start md:self-auto">
          <button id="btn-view-both" onclick="setViewMode('both')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink-dark shadow-sm transition-all">
            사진 갤러리 + 안내표
          </button>
          <button id="btn-view-table" onclick="setViewMode('table')" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium text-ink-muted hover:text-ink-dark transition-all">
            한눈에 보는 표만 보기
          </button>
        </div>
      </div>

      <!-- [A] 4종 비주얼 비교 갤러리 (데스크톱 4열 / 태블릿 2x2 / 모바일 1열) -->
      <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 mb-12">
        <!-- JS로 4개 상품 카드 렌더링 -->
      </div>

      <!-- [B] 한눈에 보는 상품 안내 및 가격표 (데스크톱 테이블 + 모바일 카드형 대응) -->
      <div class="bg-white rounded-3xl border border-hanji-border shadow-sm overflow-hidden">
        <div class="px-6 py-4 bg-hanji-soft/80 border-b border-hanji-border flex flex-wrap items-center justify-between gap-2">
          <h3 class="font-serif text-base sm:text-lg font-semibold text-ink-dark">
            모시온 품목별 상세 비교표
          </h3>
          <span class="text-xs text-ink-muted">※ 전 품목 동백꽃 참 · 구리 종 기본 포함 · 모시·매듭 색상 랜덤 발송</span>
        </div>

        <!-- 데스크톱/태블릿 가로형 표 -->
        <div class="hidden md:block overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-hanji-border text-xs font-semibold text-ink-muted bg-hanji-bg/70">
                <th class="py-4 px-5 w-28 text-center">상품 사진</th>
                <th class="py-4 px-4 w-52">상품명</th>
                <th class="py-4 px-4">디자인 및 특징</th>
                <th class="py-4 px-4 w-52">소재 및 제작 방식</th>
                <th class="py-4 px-5 w-32 text-right">가격</th>
                <th class="py-4 px-5 w-28 text-center">상세보기</th>
              </tr>
            </thead>
            <tbody id="catalog-table-body" class="divide-y divide-hanji-border text-sm">
              <!-- JS로 4개 행 렌더링 -->
            </tbody>
          </table>
        </div>

        <!-- 모바일 전용 컴팩트 표 리스트 -->
        <div id="mobile-table-list" class="md:hidden divide-y divide-hanji-border">
          <!-- JS로 4개 모바일 행 렌더링 -->
        </div>
      </div>

      <!-- 5. 수작업 공예품 안내 박스 -->
      <div class="mt-8 rounded-2xl bg-hanji-soft/80 border border-hanji-border p-5 sm:p-6 flex items-start gap-3.5">
        <span class="mt-0.5 w-5 h-5 rounded-full bg-white border border-hanji-border text-brass flex items-center justify-center text-xs font-serif font-bold shrink-0">
          註
        </span>
        <p class="text-xs sm:text-sm text-ink-muted leading-relaxed">
          <strong class="font-semibold text-ink-dark">수작업 공예품 안내</strong> — 모든 모시온 풍경은 홍현정 한지공예연구소에서 손바느질과 전통 매듭으로 직접 제작되어, 작품마다 미세한 크기나 매듭 형태의 차이가 있을 수 있습니다. 또한 <strong class="font-semibold text-camellia">모시와 매듭 색상은 랜덤으로 발송</strong>되며 색상은 선택하실 수 없습니다. 사진은 예시이며, 받으시는 작품의 색상은 사진과 다를 수 있습니다.
        </p>
      </div>

    </div>
  </section>

  <!-- 푸터 -->
  <footer class="border-t border-hanji-border bg-white/80 py-10 px-4 sm:px-6 mt-10">
    <div class="max-w-5xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
      <div>
        <p class="font-serif text-base font-semibold text-ink-dark">
          모시온 MOSI:ON · 홍현정 한지공예연구소 <span class="text-hanji-border mx-1">|</span> <span class="font-display text-xs tracking-widest text-brass">KOREAN TRADITIONAL CRAFT</span>
        </p>
      </div>
      <p class="font-serif text-xs sm:text-sm text-ink-muted">
        “ 바람이 머무는 순간 모시가 풍경이 됩니다.”
      </p>
    </div>
  </footer>

  <!-- 상품 상세 모달 (클릭 시 큰 사진 및 상세 안내 표시) -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-ink-dark/55 backdrop-blur-sm" onclick="closeModalOnBackdrop(event)">
    <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[90vh] overflow-y-auto border border-hanji-border shadow-2xl">
      <!-- 모달 상단 바 -->
      <div class="sticky top-0 z-10 bg-white/95 backdrop-blur px-6 py-4 border-b border-hanji-border flex items-center justify-between">
        <div>
          <span id="modal-badge" class="font-display text-xs font-semibold text-brass uppercase tracking-widest">MOSI:ON COLLECTION</span>
          <h3 id="modal-title" class="font-serif text-xl font-semibold text-ink-dark">상품명</h3>
        </div>
        <button onclick="closeDetailModal()" class="w-9 h-9 rounded-full bg-hanji-soft hover:bg-hanji-border flex items-center justify-center text-ink-dark transition-colors" aria-label="닫기">
          ✕
        </button>
      </div>

      <!-- 모달 본문 -->
      <div class="p-6 sm:p-8">
        <div class="grid grid-cols-1 sm:grid-cols-12 gap-6 items-start">
          <!-- 좌측 원본 세로 사진 (잘림 없이 전체 비율 유지) -->
          <div class="sm:col-span-5 bg-hanji-soft rounded-2xl border border-hanji-border p-3 flex items-center justify-center">
            <img id="modal-image" src="" alt="" class="w-full max-h-80 object-contain rounded-xl" />
          </div>

          <!-- 우측 상세 정보 표 -->
          <div class="sm:col-span-7 space-y-5">
            <div>
              <p class="text-xs text-ink-muted mb-1">판매 가격</p>
              <p id="modal-price" class="font-serif text-2xl sm:text-3xl font-bold text-ink-dark">30,000원</p>
            </div>

            <div class="rounded-2xl border border-hanji-border overflow-hidden">
              <table class="w-full text-xs sm:text-sm">
                <tbody class="divide-y divide-hanji-border">
                  <tr>
                    <th class="bg-hanji-soft/80 py-2.5 px-3.5 text-left font-medium text-ink-muted w-24">품목명</th>
                    <td id="modal-spec-name" class="py-2.5 px-3.5 text-ink-dark font-medium"></td>
                  </tr>
                  <tr>
                    <th class="bg-hanji-soft/80 py-2.5 px-3.5 text-left font-medium text-ink-muted">구성 특징</th>
                    <td id="modal-spec-summary" class="py-2.5 px-3.5 text-ink-dark leading-relaxed"></td>
                  </tr>
                  <tr>
                    <th class="bg-hanji-soft/80 py-2.5 px-3.5 text-left font-medium text-ink-muted">소재·공정</th>
                    <td id="modal-spec-material" class="py-2.5 px-3.5 text-ink-dark leading-relaxed"></td>
                  </tr>
                  <tr>
                    <th class="bg-hanji-soft/80 py-2.5 px-3.5 text-left font-medium text-ink-muted">제작처</th>
                    <td class="py-2.5 px-3.5 text-ink-dark">홍현정 한지공예연구소</td>
                  </tr>
                </tbody>
              </table>
            </div>

            <div>
              <h4 class="text-xs font-semibold text-ink-muted uppercase tracking-wider mb-1.5">디자인 설명</h4>
              <p id="modal-desc" class="text-sm text-ink-dark leading-relaxed"></p>
            </div>
          </div>
        </div>

        <!-- 모달 하단 공통 브랜드 스토리 -->
        <div class="mt-7 pt-6 border-t border-hanji-border bg-hanji-bg rounded-2xl p-5">
          <p class="text-xs font-semibold text-camellia mb-2">모시온 MOSI:ON 공통 이야기</p>
          <p class="text-xs sm:text-sm text-ink-muted leading-relaxed">
            전통한지와 모시의 결에 매료되어 걸어온 20여년, 홍현정 한지공예연구소는 한지,모시,옻칠의 천연소재로 일상의 품격을 높여주는 오브제를 빚습니다.
            자연의 결, 한국의 선, 그리고 바람의 울림, 동백꽃 참을 더해 부산의 추억을 선사하며 바람에 흔들리는 자연스러운 움직임과 은은한 울림으로 전통의 아름다움을 현대적인 감각으로 이어갑니다.
          </p>
          <p class="font-serif text-sm text-ink-dark font-medium mt-3">
            “ 바람이 머무는 순간 모시가 풍경이 됩니다.”
          </p>
        </div>
      </div>
    </div>
  </div>

  <script>
    /**
     * 모시온 4종 상품 데이터 (보내주신 실제 이미지 직접 링크 적용)
     */
    const products = [
      {
        id: 'mosion-1',
        tag: '단색 모시 · 1단',
        name: '모시온 1단 풍경',
        imageUrl: 'https://i.postimg.cc/nzbQCV1y/1danpung-gyeongdandog.jpg',
        summary: '천연 모시 1단 · 전통 국화매듭 · 부산 동백꽃 참 & 구리 종 (모시·매듭 색상 랜덤)',
        material: '천연 모시, 전통 매듭실, 구리 종, 동백꽃 참 (100% 수작업)',
        price: '30,000원',
        detailDesc: '고운 결이 살아있는 천연 모시 1단에 단아한 전통 국화매듭을 엮고, 부산의 정취를 담은 동백꽃 참과 은은한 울림의 구리 종을 더한 대표 오브제입니다. 모시와 매듭 색상은 랜덤으로 발송되어, 사진과 다른 색상의 작품을 받으실 수 있습니다.'
      },
      {
        id: 'mosion-3',
        tag: '삼색 모시 · 3단',
        name: '모시온 3단 풍경',
        imageUrl: 'https://i.postimg.cc/3N34FLzT/3danpung-gyeongdandog.jpg',
        summary: '천연 모시 3단 배색 구성 · 전통 국화매듭 · 동백꽃 참 & 구리 종 (모시·매듭 색상 랜덤)',
        material: '천연 모시 3단 배색, 전통 매듭실, 구리 종, 동백꽃 참 (100% 수작업)',
        price: '55,000원',
        detailDesc: '서로 다른 빛깔의 천연 모시가 3단으로 층층이 어우러져 바람결에 더욱 우아한 율동감과 풍성한 한국의 선을 보여주는 작품입니다. 모시 배색과 매듭 색상은 랜덤으로 발송되어, 사진과 다른 색상의 작품을 받으실 수 있습니다.'
      },
      {
        id: 'mosion-saekdong-1',
        tag: '문양 색동 · 1단',
        name: '모시온 색동 풍경 1단 (문양)',
        imageUrl: 'https://i.postimg.cc/W3LKSvRV/IMG-9174.jpg',
        summary: '전통 길상 문양이 새겨진 굵은 색동 배색 · 전통 국화매듭 · 동백꽃 참 & 구리 종 (모시·매듭 색상 랜덤)',
        material: '전통 문양 색동 원단, 전통 매듭실, 구리 종, 동백꽃 참 (100% 수작업)',
        price: '32,000원',
        detailDesc: '전통 길상 문양이 은은하게 새겨진 굵은 색동에 전통 국화매듭과 동백꽃 참을 매치하여 복(福)과 생동감을 전하는 1단 풍경입니다. 모시와 매듭 색상은 랜덤으로 발송되어, 사진과 다른 색상의 작품을 받으실 수 있습니다.'
      },
      {
        id: 'mosion-saekdong-2',
        tag: '잔줄 색동 · 1단',
        name: '모시온 색동 풍경 1단 (잔줄)',
        imageUrl: 'https://i.postimg.cc/BQMr3kDG/IMG-9175.jpg',
        summary: '경쾌한 잔줄무늬 색동 배색 · 전통 국화매듭 · 동백꽃 참 & 구리 종 (모시·매듭 색상 랜덤)',
        material: '잔줄 색동 원단, 전통 매듭실, 구리 종, 동백꽃 참 (100% 수작업)',
        price: '32,000원',
        detailDesc: '경쾌하고 세련된 잔줄무늬 색동 배색에 기품 있는 전통 국화매듭을 더해 현대적인 공간에도 잘 어우러지는 작품입니다. 모시와 매듭 색상은 랜덤으로 발송되어, 사진과 다른 색상의 작품을 받으실 수 있습니다.'
      }
    ];

    // 갤러리 카드, 데스크톱 표, 모바일 표 동시 렌더링
    function renderCatalog() {
      const gridEl = document.getElementById('gallery-grid');
      const tableBodyEl = document.getElementById('catalog-table-body');
      const mobileListEl = document.getElementById('mobile-table-list');

      gridEl.innerHTML = '';
      tableBodyEl.innerHTML = '';
      mobileListEl.innerHTML = '';

      products.forEach((item, index) => {
        // 1) 상단 4열 비주얼 비교 카드
        const card = document.createElement('article');
        card.className = 'group bg-white rounded-3xl border border-hanji-border p-5 flex flex-col justify-between shadow-sm hover:shadow-md hover:border-brass/70 transition-all duration-300 cursor-pointer';
        card.onclick = () => openDetailModal(item.id);
        card.innerHTML = `
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-full bg-hanji-soft text-[11px] font-medium text-ink-muted">
                0${index + 1} · ${item.tag}
              </span>
              <span class="text-[11px] text-camellia font-medium">동백꽃 참</span>
            </div>

            <div class="bg-hanji-soft rounded-2xl border border-hanji-border/60 p-2.5 mb-4 overflow-hidden flex items-center justify-center">
              <img 
                src="${item.imageUrl}" 
                alt="${item.name}" 
                loading="lazy"
                class="w-full h-64 object-contain rounded-xl transition-transform duration-300 group-hover:scale-105" 
              />
            </div>

            <h3 class="font-serif text-base sm:text-lg font-semibold text-ink-dark leading-snug mb-1.5 group-hover:text-camellia transition-colors">
              ${item.name}
            </h3>
            <p class="text-xs text-ink-muted leading-relaxed mb-4">
              ${item.summary}
            </p>
          </div>

          <div class="pt-3.5 border-t border-hanji-border flex items-center justify-between">
            <span class="font-serif text-lg font-bold text-ink-dark">${item.price}</span>
            <span class="text-xs font-medium text-brass group-hover:translate-x-0.5 transition-transform">
              상세보기 →
            </span>
          </div>
        `;
        gridEl.appendChild(card);

        // 2) 데스크톱 한눈에 보는 표(Table Row)
        const tr = document.createElement('tr');
        tr.className = 'hover:bg-hanji-bg/90 transition-colors cursor-pointer';
        tr.onclick = () => openDetailModal(item.id);
        tr.innerHTML = `
          <td class="py-3.5 px-5 text-center">
            <div class="w-16 h-24 mx-auto rounded-xl bg-hanji-soft border border-hanji-border/70 p-1 flex items-center justify-center overflow-hidden">
              <img 
                src="${item.imageUrl}" 
                alt="${item.name}" 
                loading="lazy"
                class="w-full h-full object-contain" 
              />
            </div>
          </td>
          <td class="py-3.5 px-4">
            <span class="block text-[11px] text-brass font-medium mb-0.5">${item.tag}</span>
            <span class="font-serif font-semibold text-ink-dark text-sm sm:text-base">${item.name}</span>
          </td>
          <td class="py-3.5 px-4 text-xs sm:text-sm text-ink-dark leading-relaxed">
            ${item.summary}
          </td>
          <td class="py-3.5 px-4 text-xs text-ink-muted leading-relaxed">
            ${item.material}
          </td>
          <td class="py-3.5 px-5 text-right font-serif font-bold text-base text-ink-dark whitespace-nowrap">
            ${item.price}
          </td>
          <td class="py-3.5 px-5 text-center">
            <button type="button" class="px-3 py-1.5 rounded-xl bg-white border border-hanji-border text-xs font-medium text-ink-dark hover:bg-ink-dark hover:text-white transition-colors">
              크게보기
            </button>
          </td>
        `;
        tableBodyEl.appendChild(tr);

        // 3) 모바일용 정리표 카드 행
        const mobileRow = document.createElement('div');
        mobileRow.className = 'p-4 flex gap-4 items-center hover:bg-hanji-bg/70 transition-colors cursor-pointer';
        mobileRow.onclick = () => openDetailModal(item.id);
        mobileRow.innerHTML = `
          <div class="w-20 h-28 shrink-0 rounded-xl bg-hanji-soft border border-hanji-border/70 p-1 flex items-center justify-center">
            <img src="${item.imageUrl}" alt="${item.name}" loading="lazy" class="w-full h-full object-contain" />
          </div>
          <div class="flex-1 min-w-0">
            <span class="inline-block text-[11px] text-brass font-medium mb-0.5">${item.tag}</span>
            <h4 class="font-serif font-semibold text-ink-dark text-base mb-1">${item.name}</h4>
            <p class="text-xs text-ink-muted leading-relaxed mb-2">${item.summary}</p>
            <div class="flex items-center justify-between pt-2 border-t border-hanji-border/60">
              <span class="font-serif font-bold text-base text-ink-dark">${item.price}</span>
              <span class="text-xs text-camellia font-medium">상세보기 →</span>
            </div>
          </div>
        `;
        mobileListEl.appendChild(mobileRow);
      });
    }

    // 보기 모드 전환 ('both': 갤러리+표 / 'table': 표만 보기)
    function setViewMode(mode) {
      const galleryEl = document.getElementById('gallery-grid');
      const btnBoth = document.getElementById('btn-view-both');
      const btnTable = document.getElementById('btn-view-table');

      if (mode === 'table') {
        galleryEl.classList.add('hidden');
        btnTable.classList.add('bg-white', 'text-ink-dark', 'shadow-sm');
        btnTable.classList.remove('text-ink-muted');
        btnBoth.classList.remove('bg-white', 'text-ink-dark', 'shadow-sm');
        btnBoth.classList.add('text-ink-muted');
      } else {
        galleryEl.classList.remove('hidden');
        btnBoth.classList.add('bg-white', 'text-ink-dark', 'shadow-sm');
        btnBoth.classList.remove('text-ink-muted');
        btnTable.classList.remove('bg-white', 'text-ink-dark', 'shadow-sm');
        btnTable.classList.add('text-ink-muted');
      }
    }

    // 상세보기 모달 열기
    function openDetailModal(productId) {
      const item = products.find(p => p.id === productId);
      if (!item) return;

      document.getElementById('modal-badge').textContent = `MOSI:ON · ${item.tag}`;
      document.getElementById('modal-title').textContent = item.name;
      document.getElementById('modal-price').textContent = item.price;
      document.getElementById('modal-spec-name').textContent = item.name;
      document.getElementById('modal-spec-summary').textContent = item.summary;
      document.getElementById('modal-spec-material').textContent = item.material;
      document.getElementById('modal-desc').textContent = item.detailDesc;

      const imgEl = document.getElementById('modal-image');
      imgEl.src = item.imageUrl;
      imgEl.alt = item.name;

      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    // 상세보기 모달 닫기
    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    function closeModalOnBackdrop(e) {
      if (e.target.id === 'detail-modal') {
        closeDetailModal();
      }
    }

    // ESC 키로 모달 닫기
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeDetailModal();
    });

    // 페이지 로드 시 렌더링
    renderCatalog();
  </script>
</body>
</html>
