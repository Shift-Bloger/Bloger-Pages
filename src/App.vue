<template>
  <div class="container">
    <!-- 星轨背景 -->
    <canvas id="trails" class="startrails-canvas"></canvas>
    <!-- 底部渐变遮罩 -->
    <div class="gradient-overlay"></div>

    <!-- 主要内容区 -->
    <main class="center-content">
      <h1 class="greeting center-text glitch" data-text="Hi, Bloger!">Hi, Bloger!</h1>

      <div class="quote-box">
        <div class="quote-text">
          <svg class="quote-icon" viewBox="0 0 24 24" width="1em" height="1em" fill="currentColor"><path d="M18 7h-3l-2 4v6h6v-6h-3zM8 7H5l-2 4v6h6v-6H8z"/></svg>
          <div class="quote-content">
            <p>گۆھەرنى ئالغۇچە تاشتىن ،<br class="mob-br"> نى سەۋدا ئۆتەر باشتىن</p>
          </div>
          <svg class="quote-icon" viewBox="0 0 24 24" width="1em" height="1em" fill="currentColor" style="align-self: flex-end;"><path d="M6 17h3l2-4V7H5v6h3zm8 0h3l2-4V7h-6v6h3z"/></svg>
        </div>
      </div>

      <div class="social-links">
        <!-- QQ -->
        <a :href="links.qq" class="social-icon icon-qq" title="QQ" target="_blank">
          <svg viewBox="0 0 1024 1024" width="1.2em" height="1.2em" fill="currentColor"><path d="M824.8 613.2c-16-51.4-34.4-94.6-62.7-165.3C766.5 262.2 689.3 112 511.5 112 331.7 112 256.2 265.2 261 447.9c-28.4 70.8-46.7 113.7-62.7 165.3-34 109.5-23 154.8-14.6 155.8 18 2.2 70.1-82.4 70.1-82.4 0 49 25.2 112.9 79.8 159-26.4 8.1-85.7 29.9-71.6 53.8 11.4 19.3 196.2 12.3 249.5 6.3 53.3 6 238.1 13 249.5-6.3 14.1-23.8-45.3-45.7-71.6-53.8 54.6-46.2 79.8-110.1 79.8-159 0 0 52.1 84.6 70.1 82.4 8.5-1.1 19.5-46.4-14.5-155.8z"/></svg>
        </a>
        <!-- 微信 -->
        <a :href="links.wechat" class="social-icon icon-wechat" title="微信" target="_blank">
          <svg viewBox="0 0 1170 1024" width="1.2em" height="1.2em" fill="currentColor"><path d="M331.428571 263.428571q0-23.428571-14.285714-37.714285t-37.714286-14.285715q-24.571429 0-43.428571 14.571429T217.142857 263.428571q0 22.285714 18.857143 36.857143t43.428571 14.571429q23.428571 0 37.714286-14t14.285714-37.428572z m424.571429 289.714286q0-16-14.571429-28.571428t-37.428571-12.571429q-15.428571 0-28.285714 12.857143T662.857143 553.142857q0 16 12.857143 28.857143t28.285714 12.857143q22.857143 0 37.428571-12.571429t14.571429-29.142857z m-134.857143-289.714286q0-23.428571-14-37.714285T569.714286 211.428571q-24.571429 0-43.428572 14.571429T507.428571 263.428571q0 22.285714 18.857143 36.857143t43.428572 14.571429q23.428571 0 37.428571-14T621.142857 263.428571z m362.857143 289.714286q0-16-14.857143-28.571428t-37.142857-12.571429q-15.428571 0-28.285714 12.857143T890.857143 553.142857q0 16 12.857143 28.857143t28.285714 12.857143q22.285714 0 37.142857-12.571429t14.857143-29.142857z m-152-226.857143q-17.714286-2.285714-40-2.285714-96.571429 0-177.714286 44T486.571429 487.142857 440 651.428571q0 44.571429 13.142857 86.857143-20 1.714286-38.857143 1.714286-14.857143 0-28.571428-0.857143t-31.428572-3.714286-25.428571-4-31.142857-6-28.571429-6l-144.571428 72.571429 41.142857-124.571429Q0 551.428571 0 387.428571q0-96.571429 55.714286-177.714285t150.857143-127.714286T414.285714 35.428571q100.571429 0 190 37.714286t149.714286 104.285714T832 326.285714z m338.285714 320.571429q0 66.857143-39.142857 127.714286T1025.142857 885.142857l31.428572 103.428572-113.714286-62.285715q-85.714286 21.142857-124.571429 21.142857-96.571429 0-177.714285-40.285714T512.857143 797.714286 466.285714 646.857143t46.571429-150.857143T640.571429 386.571429t177.714285-40.285715q92 0 173.142857 40.285715t130 109.714285T1170.285714 646.857143z"/></svg>
        </a>
        <!-- B站 -->
        <a :href="links.bilibili" class="social-icon icon-bilibili" title="B站" target="_blank">
          <svg viewBox="0 0 1054 1024" width="1.2em" height="1.2em" fill="currentColor"><path d="M734.991059 952.741647H320.391529v14.155294c0 15.179294-5.481412 29.274353-16.263529 39.996235-10.541176 10.691765-24.485647 16.474353-39.484235 16.474353s-28.943059-6.204235-39.514353-16.474353c-10.541176-10.059294-16.052706-24.816941-16.052706-40.026352v-14.125177h-27.437177C81.317647 952.741647 0 877.025882 0 783.480471V337.618824c0-93.063529 81.317647-169.261176 181.609412-169.261177h199.378823L273.950118 71.860706c-19.425882-17.558588-20.690824-36.141176-3.373177-55.838118 17.317647-19.696941 35.689412-20.961882 55.115294-3.433412l172.122353 155.768471h57.886118L728.244706 12.378353c19.395765-17.528471 37.767529-16.474353 55.115294 3.433412 17.287529 19.666824 16.263529 38.279529-3.403294 55.838117l-107.068235 97.129412h200.643764c51.320471 0 100.291765 20.329412 134.324706 55.416471a157.906824 157.906824 0 0 1 46.230588 114.055529v445.891765c0 93.063529-81.317647 169.261176-181.609411 169.261176h-27.256471v14.095059c0 15.209412-5.481412 29.334588-16.263529 40.026353-10.541176 10.691765-24.485647 16.474353-39.484236 16.474353s-28.943059-5.571765-39.514353-16.474353a56.32 56.32 0 0 1-16.263529-40.026353v-14.757647h1.295059z m-148.690824-195.764706c8.432941 0 16.685176-2.770824 23.43153-7.920941l50.055529-37.857882c7.830588-4.517647 11.625412-13.071059 11.203765-22.046118a22.648471 22.648471 0 0 0-14.576941-19.696941 21.865412 21.865412 0 0 0-23.883294 4.517647l-44.574118 33.792-32.286118-40.026353a39.032471 39.032471 0 0 0-29.997176-14.757647c-11.625412 0-22.799059 5.12-29.997177 14.155294l-32.948706 39.544471-38.430117-32.075295a22.768941 22.768941 0 0 0-22.799059-4.517647 22.377412 22.377412 0 0 0-14.576941 17.980236 24.907294 24.907294 0 0 0 8.432941 22.046117l43.52 36.592942a39.092706 39.092706 0 0 0 54.693647-5.12l31.683765-38.309648 31.262117 38.942118c6.746353 8.975059 17.950118 14.757647 29.786353 14.757647z m-194.529882-260.186353c19.004235-4.517647 31.683765-23.732706 27.256471-42.767059a33.490824 33.490824 0 0 0-15.661177-23.130353c-7.800471-5.12-17.709176-6.836706-27.226353-5.12l-175.495529 40.658824c-19.425882 3.824941-31.683765 23.732706-27.256471 42.767059a35.177412 35.177412 0 0 0 42.255059 27.617882l176.128-40.026353z m271.811765 0l175.525647 40.658824c12.227765 2.770824 25.539765-1.716706 34.002823-11.354353 8.432941-9.637647 11.173647-23.100235 7.168-35.508706a35.328 35.328 0 0 0-26.804706-24.184471l-175.525647-40.658823a32.707765 32.707765 0 0 0-27.226353 5.150117c-7.830588 5.12-13.312 13.492706-15.661176 23.100236-3.162353 18.401882 9.728 38.098824 28.521412 42.797176z"/></svg>
        </a>
        <!-- 抖音 -->
        <a :href="links.douyin" class="social-icon icon-douyin" title="抖音" target="_blank">
          <svg viewBox="0 0 24 24" width="1.4em" height="1.4em" fill="currentColor"><path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-2.88 2.5 2.89 2.89 0 0 1-2.89-2.89 2.89 2.89 0 0 1 2.89-2.89c.28 0 .54.04.79.1v-3.5a6.37 6.37 0 0 0-.79-.05A6.34 6.34 0 0 0 3.15 15.2a6.34 6.34 0 0 0 6.34 6.34 6.34 6.34 0 0 0 6.34-6.34V8.81a8.23 8.23 0 0 0 4.76 1.52V6.89a4.85 4.85 0 0 1-1-.2z"/></svg>
        </a>
        <!-- 视频号 -->
        <a :href="links.wechatVideo" class="social-icon icon-wechat-video" title="视频号" target="_blank">
          <svg viewBox="0 0 1024 1024" width="1.2em" height="1.2em" fill="currentColor"><path d="M118.81813333 106.3936c87.27893333-26.2144 192.03413333 75.1616 358.46826667 346.9312 18.70506667 30.5152 34.7136 55.46666667 35.60106667 55.5008 0.88746667 0 17.74933333-26.4192 37.41013333-58.70933333 165.51253333-271.53066667 270.336-371.3024 359.35573333-342.08426667 56.55893333 18.56853333 80.41813333 73.18186667 80.21333334 183.63733333-0.4096 214.86933333-103.69706667 551.59466667-188.0064 612.89813334-69.4272 50.44906667-173.1584-13.07306667-269.85813334-165.30773334-9.59146667-15.1552-18.36373333-27.57973333-19.42186666-27.61386666-1.05813333 0-9.59146667 12.32213333-18.944 27.4432-50.96106667 82.39786667-113.4592 146.26133333-167.04853334 170.7008-26.04373333 11.8784-71.33866667 13.5168-90.45333333 3.24266666-52.08746667-27.98933333-110.72853333-149.504-156.16-323.72053333C7.3728 310.95466667 21.504 135.68 118.81813333 106.3936zM848.31573333 217.088c-55.26186667 42.93973333-126.49813333 138.58133333-230.8096 309.93066667l-49.2544 80.82773333 16.86186667 30.17386667c42.35946667 75.94666667 91.30666667 139.81013333 130.79893333 170.66666666 26.76053333 20.95786667 35.60106667 16.55466667 58.9824-29.4912 73.5232-144.55466667 136.192-440.7296 115.712-547.19146666-6.144-32.0512-15.80373333-35.46453333-42.2912-14.91626667zM143.73546667 207.9744c-19.72906667 19.49013333-14.60906667 145.8176 10.99093333 271.90613333 30.89066667 152.23466667 95.91466667 329.3184 124.5184 339.2512 27.81866667 9.65973333 104.31146667-77.824 164.38613333-188.0064l13.14133334-24.13226666-42.15466667-69.18826667c-112.98133333-185.344-186.64106667-284.3648-240.8448-323.72053333-16.65706667-12.0832-22.7328-13.312-30.03733333-6.10986667z"/></svg>
        </a>
        <!-- GitHub -->
        <a :href="links.github" class="social-icon icon-github" title="GitHub" target="_blank">
          <svg viewBox="0 0 24 24" width="1.4em" height="1.4em" fill="currentColor"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
        </a>
        <!-- Gitee -->
        <a :href="links.gitee" class="social-icon icon-gitee" title="Gitee" target="_blank">
          <svg viewBox="0 0 24 24" width="1.4em" height="1.4em" fill="currentColor"><path d="M11.984 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.016 0zm6.09 5.333c.328 0 .593.266.592.593v1.482a.594.594 0 0 1-.593.592H9.777c-.982 0-1.778.796-1.778 1.778v5.926c0 .327.266.592.593.592h5.926c.327 0 .593-.265.593-.592v-2.37a.593.593 0 0 0-.593-.593h-2.074a.593.593 0 0 1-.593-.592v-1.482a.593.593 0 0 1 .593-.592h5.926c.327 0 .593.265.593.592v5.037a3.556 3.556 0 0 1-3.556 3.556H7.556a3.556 3.556 0 0 1-3.556-3.556V9.778a4.445 4.445 0 0 1 4.445-4.445h9.63z"/></svg>
        </a>
      </div>

      <!-- 作品集 -->
      <div class="works-section">
        <div class="carousel">
          <a v-for="(work, i) in carouselWorks" :key="'c'+i" :href="work.url" class="work-card" :class="carouselClass(i)" target="_blank">
            <div class="work-icon" v-html="work.icon"></div>
            <h2 class="work-title">{{ work.title }}</h2>
            <p class="work-desc">{{ work.desc }}</p>
          </a>
        </div>
      </div>
    </main>

    <footer class="footer">
      <p>Copyright &copy; Bloger · <a href="https://beian.miit.gov.cn/" target="_blank" style="color: #fff;text-decoration: none;">新ICP备2023004295号-1</a></p>
    </footer>
  </div>
</template>

<script setup>
import { onMounted, onUnmounted, ref, computed } from 'vue'

const links = {
  qq: import.meta.env.VITE_QQ_URL || '#',
  wechat: import.meta.env.VITE_WECHAT_URL || '#',
  bilibili: import.meta.env.VITE_BILIBILI_URL || '#',
  wechatVideo: import.meta.env.VITE_WECHAT_VIDEO_URL || '#',
  douyin: import.meta.env.VITE_DOUYIN_URL || '#',
  github: import.meta.env.VITE_GITHUB_URL || '#',
  gitee: import.meta.env.VITE_GITEE_URL || '#',
}

const works = [
  {
    title: 'Bloger',
    desc: 'بىلوگىر تېخنىكا مۇنبىرى',
    url: import.meta.env.VITE_WORK_WP_URL || '#',
    icon: `<svg viewBox="0 0 24 24" width="2.4em" height="2.4em"><path fill="#21759B" d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 1.5c4.69 0 8.5 3.81 8.5 8.5 0 4.69-3.81 8.5-8.5 8.5-4.69 0-8.5-3.81-8.5-8.5 0-4.69 3.81-8.5 8.5-8.5zM4.2 12c0 2.61 1.27 4.93 3.22 6.37L5.1 14.1c-.5-1.24-.8-2.58-.8-3.98 0-.04 0-.08.01-.12H4.2zm7.8 7.8c-.79 0-1.55-.13-2.27-.36l2.41-7.01 2.47 6.77c.02.04.03.08.05.12-.82.3-1.7.48-2.63.48h-.03zm1.1-11.64c.48-.02.92-.08.92-.08.43-.05.38-.69-.05-.66 0 0-1.31.1-2.15.1-.79 0-2.13-.1-2.13-.1-.43-.02-.49.63-.05.66 0 0 .41.06.84.08l1.25 3.43-1.76 5.27-2.93-8.7c.48-.02.92-.08.92-.08.43-.05.38-.69-.05-.66 0 0-1.31.1-2.15.1-.15 0-.33 0-.52-.01A8.47 8.47 0 0 1 12 3.5c2.22 0 4.25.85 5.77 2.24-.04 0-.07-.01-.11-.01-.8 0-1.37.7-1.37 1.44 0 .67.39 1.24.8 1.91.31.54.67 1.24.67 2.25 0 .7-.27 1.51-.62 2.64l-.82 2.73-2.96-8.81z"/></svg>`
  },
  {
    title: 'Tools',
    desc: 'بىلوگىر تېخنىكا ساندۇقى',
    url: import.meta.env.VITE_WORK_VUE_URL || '#',
    icon: `<svg viewBox="0 0 24 24" width="2.4em" height="2.4em"><path fill="#42B883" d="M2 3h3.5L12 15l6.5-12H22L12 21 2 3zm7 0h2.5L12 4.6 12.5 3H15l-3 5.5L9 3z"/></svg>`
  },
  {
    title: 'Editor',
    desc: 'بىلوگىر سالون تەھرىرلىگۈچ',
    url: import.meta.env.VITE_WORK_TS_URL || '#',
    icon: `<svg viewBox="0 0 24 24" width="2.4em" height="2.4em"><path fill="#3178C6" d="M1.125 0C.502 0 0 .502 0 1.125v21.75C0 23.498.502 24 1.125 24h21.75c.623 0 1.125-.502 1.125-1.125V1.125C24 .502 23.498 0 22.875 0zm17.363 9.75c.612 0 1.154.037 1.627.111a6.38 6.38 0 0 1 1.306.34v2.458a3.95 3.95 0 0 0-.643-.361 5.093 5.093 0 0 0-.717-.26 5.453 5.453 0 0 0-1.426-.2c-.3 0-.573.028-.819.086a2.1 2.1 0 0 0-.623.242c-.17.104-.3.229-.393.374a.888.888 0 0 0-.14.49c0 .196.053.373.156.529.104.156.252.304.443.444s.42.276.69.394.57.24.905.36c.46.17.875.358 1.244.57.37.21.684.457.943.744.259.286.458.623.598 1.01.14.388.21.856.21 1.403 0 .596-.108 1.103-.324 1.52-.216.417-.515.755-.897 1.015-.382.26-.835.45-1.358.57-.523.12-1.09.18-1.698.18-.608 0-1.19-.06-1.747-.18a6.075 6.075 0 0 1-1.435-.495v-2.61a4.72 4.72 0 0 0 .756.495c.286.156.582.28.89.374.307.093.612.16.914.198.302.04.584.058.846.058.3 0 .573-.028.819-.085.246-.058.456-.14.629-.247.173-.108.306-.242.398-.403.093-.16.14-.35.14-.573a1.07 1.07 0 0 0-.174-.603 1.858 1.858 0 0 0-.489-.494 5.067 5.067 0 0 0-.762-.446 21.22 21.22 0 0 0-.998-.444c-.448-.17-.86-.363-1.237-.582a4.466 4.466 0 0 1-.968-.744 3.06 3.06 0 0 1-.636-1.015c-.152-.393-.228-.843-.228-1.35 0-.573.11-1.073.33-1.5.22-.427.517-.78.893-1.058.376-.278.818-.487 1.327-.627A5.86 5.86 0 0 1 18.488 9.75zM9.452 10.018h5.872v2.12H13.14v8.632h-2.504V12.14H9.452z"/></svg>`
  }
]

// 幻灯片逻辑 - 无限循环3D轮播
const currentSlide = ref(0)
let slideTimer = null

// 生成5份用于无限循环：[尾1, 尾2, ...原始3个, 头1, 头2]
const carouselWorks = computed(() => {
  const n = works.length
  const before = works.slice(-2) // 最后2个放前面
  const after = works.slice(0, 2)  // 前2个放后面
  return [...before, ...works, ...after]
})

function carouselClass(i) {
  const n = works.length
  const center = currentSlide.value + 2 // 偏移2因为前面有2个克隆
  const diff = i - center
  if (diff === 0) return 'card-center'
  if (diff === -1 || diff === n - 1) return 'card-left'
  if (diff === 1 || diff === -(n - 1)) return 'card-right'
  return 'card-hidden'
}

function startSlideshow() {
  slideTimer = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % works.length
  }, 5000)
}

let resizeHandler = null

onMounted(() => {
  const trails = document.getElementById('trails')
  const offscreen = document.createElement('canvas')

  let w, h
  trails.width = w = trails.offsetWidth
  trails.height = h = trails.offsetHeight

  const maxDim = Math.max(w, h)
  offscreen.width = maxDim * 2.6
  offscreen.height = maxDim * 2.6

  const ctx = trails.getContext('2d')
  const offCtx = offscreen.getContext('2d')

  ctx.fillStyle = 'rgba(0,0,0,1)'
  ctx.fillRect(0, 0, w, h)

  function rand(min, max) {
    return min + Math.round(Math.random() * (max - min))
  }

  function randomColor() {
    const r = rand(120, 255)
    const g = rand(120, 255)
    const b = rand(120, 255)
    const a = rand(30, 100) / 100
    return `rgba(${r},${g},${b},${a})`
  }

  // 生成星星
  const stars = []
  const STAR_COUNT = 18000
  for (let i = 0; i < STAR_COUNT; i++) {
    stars.push({
      x: rand(-offscreen.width, offscreen.width),
      y: rand(-offscreen.height, offscreen.height),
      size: 1.2,
      color: randomColor()
    })
  }

  // 在离屏 canvas 上绘制星星
  for (const star of stars) {
    offCtx.beginPath()
    offCtx.arc(star.x, star.y, star.size, 0, Math.PI * 2, true)
    offCtx.fillStyle = star.color
    offCtx.closePath()
    offCtx.fill()
  }

  // 随机旋转方向
  const direction = Math.random() > 0.5 ? 1 : -1
  const rotAngle = 0.025 * Math.PI / 180 * direction

  // 随机旋转中心（四个角落之一）
  const corners = [[0, 0], [w, 0], [0, h], [w, h]]
  const corner = corners[Math.floor(Math.random() * 4)]
  ctx.translate(corner[0], corner[1])

  let frameCount = 0

  function animate() {
    // 将离屏 canvas 绘制到主 canvas（偏移使旋转中心对齐）
    ctx.drawImage(offscreen, -offscreen.width / 2, -offscreen.height / 2)

    frameCount++
    // 200帧后开始渐隐拖尾
    if (frameCount > 200 && frameCount % 8 === 0) {
      ctx.fillStyle = 'rgba(0,0,0,0.04)'
      ctx.fillRect(-maxDim * 3, -maxDim * 3, maxDim * 6, maxDim * 6)
    }

    // 微旋转产生星轨效果
    ctx.rotate(rotAngle)

    requestAnimationFrame(animate)
  }

  animate()

  // 启动作品集幻灯片
  startSlideshow()

  // 窗口 resize 适配
  resizeHandler = () => {
    w = trails.offsetWidth
    h = trails.offsetHeight
    trails.width = w
    trails.height = h
    ctx.fillStyle = 'rgba(0,0,0,1)'
    ctx.fillRect(0, 0, w, h)
    const newCorner = corners[Math.floor(Math.random() * 4)]
    ctx.translate(newCorner[0], newCorner[1])
  }
  window.addEventListener('resize', resizeHandler)
})

onUnmounted(() => {
  if (resizeHandler) {
    window.removeEventListener('resize', resizeHandler)
  }
  if (slideTimer) {
    clearInterval(slideTimer)
  }
})
</script>

<style scoped>
/* 字体定义 */
@font-face {
  font-family: 'Pacifico';
  src: url('/Pacifico.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}

@font-face {
  font-family: 'Shift';
  src: url('/Shift.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}

/* 组件级样式 */
.container {
  width: 100%;
  height: 100vh;
  position: relative;
  overflow: hidden;
}

/* 星轨 canvas 背景 */
.startrails-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -2;
  background: #000;
}

/* 底部渐变遮罩 */
.gradient-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  z-index: -1;
  pointer-events: none;
}

/* 主内容区 */
.center-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: white;
  width: 80%;
  max-width: 700px;
  z-index: 10;
}

.greeting {
  font-family: 'Pacifico', cursive;
  font-size: 4rem;
  line-height: 2;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  animation: fadeInDown 1s ease forwards;
}

.quote-box {
  margin-bottom: 20px;
  padding: 20px;
  animation: fadeInUp 1s ease 0.5s forwards;
  opacity: 0;
}

.quote-text {
  display: flex;
  justify-content: space-between;
  font-size: 20px;
  line-height: 1.6;
}

.quote-content {
  flex: 1;
  margin: 20px;
  direction: rtl;
  font-family: 'Shift', sans-serif;
}

.social-links {
  margin-bottom: 20px;
  display: flex;
  justify-content: center;
  gap: 16px;
  padding: 10px;
  animation: fadeInUp 1s ease 0.8s forwards;
  opacity: 0;
}

.social-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  min-width: 42px;
  min-height: 42px;
  border-radius: 50%;
  color: white;
  font-size: 1.2rem;
  text-decoration: none;
  transition: transform 0.3s, box-shadow 0.3s;
  flex-shrink: 0;
}

.social-icon:hover {
  transform: scale(1.15) translateY(-3px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.icon-qq { background: #12B7F5; }
.icon-wechat { background: #07C160; }
.icon-bilibili { background: #FB7299; }
.icon-wechat-video { background: #FF9908; }
.icon-douyin { background: #1f1f1f; }
.icon-github { background: #24292F; }
.icon-gitee { background: #C71D23; }

/* 作品集 - 3D轮播 */
.works-section {
  margin-bottom: 20px;
  position: relative;
  width: 100%;
  animation: fadeInUp 1s ease 1.1s forwards;
  opacity: 0;
}

.carousel {
  position: relative;
  width: 100%;
  height: 180px;
  perspective: 800px;
}

.work-card {
  position: absolute;
  left: 50%;
  top: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 24px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.1);
  text-decoration: none;
  color: #fff;
  min-width: 160px;
  transition: all 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
  pointer-events: none;
}

.work-card:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
}

.card-center {
  transform: translate(-50%, -50%) scale(1);
  opacity: 1;
  z-index: 3;
  pointer-events: auto;
}

.card-left {
  transform: translate(calc(-50% - 180px), -50%) scale(0.85);
  opacity: 0.5;
  z-index: 2;
  filter: blur(1px);
}

.card-right {
  transform: translate(calc(-50% + 180px), -50%) scale(0.85);
  opacity: 0.5;
  z-index: 2;
  filter: blur(1px);
}

.card-hidden {
  transform: translate(-50%, -50%) scale(0.6);
  opacity: 0;
  z-index: 1;
}

.work-icon {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.work-title {
  font-family: 'Pacifico', cursive;
  font-size: 1.1rem;
  margin: 0 0 6px 0;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.4);
}

.work-desc {
  font-family: 'Shift', sans-serif;
  font-size: 0.8rem;
  margin: 0;
  opacity: 0.7;
  white-space: nowrap;
}

/* 动画定义 */
@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 底部样式 */
.footer {
  position: absolute;
  bottom: 0;
  color: #fff;
  width: 100%;
  text-align: center;
  line-height: 2;
  font-size: 14px;
  z-index: 0;
  padding: 10px;
  opacity: 0;
  animation: fadeInUp 1s ease 1s forwards;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .greeting {
    font-size: 3rem;
  }
  .mob-br {
    display: block;
  }
  .social-links {
    flex-wrap: nowrap;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    justify-content: flex-start;
    padding: 10px;
    scroll-snap-type: x mandatory;
    scroll-padding-left: calc(50% - 21px);
    scrollbar-width: none;
    -ms-overflow-style: none;
  }
  .social-links::-webkit-scrollbar {
    display: none;
  }
  .social-icon {
    scroll-snap-align: center;
  }
  .card-left {
    transform: translate(calc(-50% - 120px), -50%) scale(0.8);
  }
  .card-right {
    transform: translate(calc(-50% + 120px), -50%) scale(0.8);
  }
}
@media (min-width: 769px) {
  .mob-br {
    display: none;
  }
}
</style>