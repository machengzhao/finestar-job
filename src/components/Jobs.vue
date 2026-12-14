<!-- JobOpenRoles.vue -->
<template>
  <div class="job-open-roles">
    <!-- 头部标题区域 -->
    <div class="page-header">
      <div class="header-left">
        <div class="en-subtitle">OPEN ROLES</div>
        <h1 class="main-title">在招岗位</h1>
        <div class="desc-en">NINE JOB FAMILIES · UPDATED WEEKLY</div>
      </div>
      <div class="header-right-tip">
        搜索岗位名称。所有岗位默认支持全球远程。
      </div>
    </div>
    <!-- 筛选栏：搜索 +薪资 +一键清空 -->
    <div class="filter-bar">
      <input
        v-model="searchKeyword"
        @input="handleFilterChange"
        class="search-input"
        placeholder="搜索岗位名称，例如：制作 /剪辑 /生成 /Go / 算法 / 产品经理--【岗位99%远程办公】" />
      <div class="select-wrap">
        <select v-model="salaryVal" @change="handleFilterChange" class="filter-select">
          <option value="all">全部薪资区间</option>
          <option value="15k-below">15K 以下</option>
          <option value="15k-20k">15K‑20K</option>
          <option value="20k-25k">20K‑25K</option>
          <option value="25k-35k">25K‑35K</option>
          <option value="35k-up">35K 以上</option>
          <option value="negotiate">面议</option>
        </select>
      </div>
      <button class="btn-clear" @click="handleClearAll">清空条件</button>
    </div>
    <!-- 主体：左侧分类 + 右侧岗位卡片 -->
    <div class="main-body">
      <!-- 左侧职能分类 -->
      <div class="sidebar">
        <div class="sidebar-title">JOB FAMILIES</div>
        <div
          v-for="item in familyList"
          :key="item.key"
          @click="currentFamily = item.key"
          :class="['family-item', { active: currentFamily === item.key }]"
        >
          <span class="label">{{ item.label }}</span>
          <span class="count">{{ familyCounts[item.key] || 0 }}</span>
        </div>
      </div>
      <!-- 右侧岗位区域 -->
      <div class="job-content">
        <div class="match-text">匹配到 <span class="num">{{ displayJobs.length }}</span> 个岗位</div>
        <div class="card-grid">
          <div v-for="(job,index) in paginatedJobs" :key="index + 1" class="job-card">
            <div class="card-top">
              <h3 class="job-name">{{ job.title }}</h3>
            </div>
            <div class="card-tags-row1">
              <span class="tag-salary">{{ job.salaryRaw}}</span>
              <!-- <span  class="tag-mode">Remote 远程办公</span> -->
              <span class="tag-mode">{{ getWorkModeTag(job).text }}</span>
            </div>
            <div class="card-tags-row2">
              <span class="tag-cat">职位更新时间：{{  job?.recruitingDetails?.requestedDate}}</span>
            </div>
            <div class="card-buttons">
              <button class="btn-detail" @click="openDetail(job)">查看详情</button>
              <button class="btn-apply">
                 <a style="cursor: pointer;" class="float-btn contact" href="https://t.me/remote0007_jobs" target="_blank"  >
                TG纸飞机投递
                </a>
              </button>
            </div>
          </div>
        </div>
      <!-- add new code 分页条 -->
      
         <div class="pagination" v-if="totalPages > 0">
          <button
            class="page-btn nav-btn"
            :disabled="currentPage === 1"
            @click="goToPage(1)"
          >首页</button>
          <button
            class="page-btn nav-btn"
            :disabled="currentPage === 1"
            @click="goToPage(currentPage - 1)"
          >上一页</button>
          <button
            v-for="p in pageNumbers"
            :key="p"
            :class="['page-btn', 'num-btn', { active: p === currentPage }]"
            @click="goToPage(p)"
          >{{ p }}</button>
          <button
            class="page-btn nav-btn"
            :disabled="currentPage === totalPages"
            @click="goToPage(currentPage + 1)"
          >下一页</button>
          <button
            class="page-btn nav-btn"
            :disabled="currentPage === totalPages"
            @click="goToPage(totalPages)"
          >尾页</button>
          <span class="page-jump">
            跳至
            <input
              v-model.number="jumpPage"
              type="number"
              min="1"
              :max="totalPages"
              class="jump-input"
              @keyup.enter="handleJump"
            />
            页
            <button class="page-btn go-btn" @click="handleJump">确定</button>
          </span>
          <span class="page-total">共 {{ totalPages }} 页 / {{ displayJobs.length }} 个岗位</span>
        </div>
 
   
      </div>
    </div>
    <!-- JD详情弹窗 -->
    <div v-if="showModal" class="modal-mask" @click.self="closeDetail">
      <div class="modal-wrap">
        <div class="modal-header">
          <h2>{{ currentJob.title }}</h2>
          <button class="modal-close" @click="closeDetail">✕</button>
        </div>
        <div class="modal-tags">
          <span class="tag-salary"> {{ currentJob.salaryRaw }}</span>
          <!-- <span  class="tag-mode">Remote 远程办公</span> -->
          
          <span class="tag-mode">{{ getWorkModeTag(currentJob).text }}</span>

          <span class="tag-cat">{{ currentJob.category  }}</span> 
   
        </div>
        <div class="modal-body">
        <div class="jd-block">
            <h4>岗位职责 && 任职要求</h4>
            <div class="jd-content">{{ currentJob?.jd }}</div>
            </div>
            
        </div>
    
        <div class="modal-footer">
          <button class="modal-btn-cancel" @click="closeDetail">关闭</button>
          <button class="modal-btn-apply">
              <a style="cursor: pointer;" class="float-btn contact" href="https://t.me/remote0007_jobs" target="_blank"  >
                立即投递
                </a>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, computed,watch } from 'vue'
import jobsData from './data.json'
const originJobs = ref(jobsData);

// 左侧职能分类，携带关键词，根据title自动匹配
const familyList = ref([
  { key: 'all', label: '全部岗位', keywords: [] },
  { key: 'yunying', label: '运营/推广/市场/新媒体/seo', keywords: ['运营','推广','市场','新媒体','seo'] },
  { key: 'jianji', label: 'AI视频剪辑//制作/AIGC/短剧', keywords: ['剪辑','生成师','视频制作','AIGC','短剧'] },
  { key: 'bianji', label: '编辑员/内容编辑', keywords: ['编辑员','内容编辑'] },
  { key: 'go', label: 'go/后端/全栈/算法', keywords: ['go','后端','全栈','算法'] },
  { key: 'test', label: '测试/安全渗透', keywords: ['测试','安全渗透'] },
  { key: 'web', label: '前端/Java/全栈/移动端', keywords: ['前端','java','移动端'] },
  { key: 'php', label: '大数据 ios php', keywords: ['大数据','ios','php'] },
  { key: 'devops', label: '运维devops', keywords: ['运维','devops'] },
  { key: 'ai', label: 'AI/Agent/算法', keywords: ['ai','agent'] },
  { key: 'ui', label: 'UI设计/美术/原画师/设计师', keywords: ['ui','美术','原画师','设计师'] },
  { key: 'xiangmu', label: '项目/商务经理', keywords: ['项目','商务经理'] },
  { key: 'chanpin', label: '产品经理', keywords: ['产品经理'] },
  { key: 'hr', label: '[职能]HR/财务/助理/行政/客服', keywords: ['hr','hrbp','ssc','财务','审计','助理','行政','客服'] },
  { key: 'daoyan', label: '主编/编剧/编导/导演', keywords: ['主编','编剧','编导','导演'] },
])
const currentFamily = ref('all')
// 筛选状态
const searchKeyword = ref('')
const salaryVal = ref('all')
const workModeVal = ref('all')
// 弹窗状态
const showModal = ref(false)
const currentJob = ref({})

const handleFilterChange = () => {
  searchKeyword.value = searchKeyword.value.trim()
}

/** 根据岗位title自动返回familyKey，不匹配返回null */
const getFamilyKeyByTitle = (title) => {
  if(!title) return null
  const t = title.toLowerCase()
  for(const item of familyList.value){
    if(item.key === 'all') continue
    if(item.keywords.some(k => t.includes(k.toLowerCase()))){
      return item.key
    }
  }
  return null
}

// 把 "20-40k" / "18k" / "面议" 这类字符串解析成 { min, max }（单位: K）
const parseSalaryRange = (salaryStr) => {
  if (!salaryStr || salaryStr.includes('面议')) return null
  const nums = salaryStr.match(/\d+(\.\d+)?/g)
  if (!nums || nums.length === 0) return null
  const values = nums.map(Number)
  const min = values[0]
  const max = values.length > 1 ? values[1] : values[0]
  return { min, max }
}

// 判断某个岗位的薪资是否命中选中的区间桶（修复字段为salaryRaw）
const matchSalaryBucket = (job, bucket) => {
  if (bucket === 'all') return true
  if (bucket === 'negotiate') {
    return job.salaryTag === 'negotiate' || (job.salaryRaw || '').includes('面议')
  }
  const range = parseSalaryRange(job.salaryRaw)
  if (!range) return false
  const { min, max } = range
  switch (bucket) {
    case '15k-below':
      return min < 15
    case '15k-20k':
      return max >= 15 && min <= 20
    case '20k-25k':
      return max >= 20 && min <= 25
    case '25k-35k':
      return max >= 25 && min <= 35
    case '35k-up':
      return max > 35
    default:
      return true
  }
}

// 弹窗打开关闭
const openDetail = (job) => {
  currentJob.value = { ...job }
  showModal.value = true
}
const closeDetail = () => {
  showModal.value = false
  currentJob.value = {}
}

/**
 * 判断岗位是远程还是坐班
 * @param {Object} job 岗位对象 title / notes
 * @returns {Object} {text:展示文本, isRemote:布尔}
 */
const getWorkModeTag = (job) => {
  const text = ((job.title || '') + ' ' + (job.notes || '')).toLowerCase()
  // 出现这些关键词判定为坐班 onsite
  const onsiteKeywords = [
    '本地','坐班','onsite','伦敦','英国','美国','台湾','欧洲',
    '越南','泰国','马来西亚','印尼','菲律宾','新加坡'
  ]
  const isOnsite = onsiteKeywords.some(kw => text.includes(kw.toLowerCase()))
  if(isOnsite){
    return { text: 'On‑site 坐班', isRemote: false }
  }else{
    return { text: 'Remote 远程办公', isRemote: true }
  }
}



// 搜索 +薪资 +工作模式过滤（不含左侧职能分类），供 displayJobs 和 familyCounts 共用
const searchSalaryModeFiltered = computed(() => {
  const kw = searchKeyword.value.trim().toLowerCase()
  return originJobs.value?.jobs.filter(job => {
    // 岗位名称搜索
    if (kw && !job.title.toLowerCase().includes(kw)) {
      return false
    }
    // 薪资
    if (!matchSalaryBucket(job, salaryVal.value)) {
      return false
    }
    return true
  })
})

// 全部过滤逻辑：分类 +搜索 +薪资 +工作模式
const displayJobs = computed(() => {
  return searchSalaryModeFiltered.value.filter(job => {
    if (currentFamily.value !== 'all') {
      const jobFamilyKey = getFamilyKeyByTitle(job.title)
      if(jobFamilyKey !== currentFamily.value){
        return false
      }
    }
    return true
  })
})

// 每个左侧分类当前实际匹配到的岗位数（跟随搜索/薪资实时变化）
const familyCounts = computed(() => {
  const counts = {}
  familyList.value.forEach(item => {
    if(item.key === 'all'){
      counts[item.key] = searchSalaryModeFiltered.value.length
    }else{
      counts[item.key] = searchSalaryModeFiltered.value.filter(job=>{
        return getFamilyKeyByTitle(job.title) === item.key
      }).length
    }
  })
  return counts
})

/* ==================== 分页 ==================== */
const PAGE_SIZE = 12
const currentPage = ref(1)
const jumpPage = ref('')

const totalPages = computed(() => {
  return Math.max(1, Math.ceil(displayJobs.value.length / PAGE_SIZE))
})

const paginatedJobs = computed(() => {
  const start = (currentPage.value - 1) * PAGE_SIZE
  return displayJobs.value.slice(start, start + PAGE_SIZE)
})

const pageNumbers = computed(() => {
  const total = totalPages.value
  const cur = currentPage.value
  const maxShow = 5
  if (total <= maxShow) {
    return Array.from({ length: total }, (_, i) => i + 1)
  }
  let start = Math.max(1, cur - Math.floor(maxShow / 2))
  let end = start + maxShow - 1
  if (end > total) {
    end = total
    start = end - maxShow + 1
  }
  return Array.from({ length: end - start + 1 }, (_, i) => start + i)
})

const goToPage = (p) => {
  const target = Math.min(Math.max(1, Number(p) || 1), totalPages.value)
  if (target === currentPage.value) return
  currentPage.value = target
  scrollToJobsTop()
}
const handleJump = () => {
  const p = Number(jumpPage.value)
  if (!p || p < 1 || p > totalPages.value) {
    jumpPage.value = ''
    return
  }
  goToPage(p)
  jumpPage.value = ''
}

const scrollToJobsTop = () => {
  const el = document.getElementById('Jobs')
  if (!el) return
  const headerHeight = 80
  const top = el.offsetTop - headerHeight
  window.scrollTo({ top, behavior: 'smooth' })
}

// 一键清空筛选
const handleClearAll = ()=>{
  searchKeyword.value = ''
  salaryVal.value = 'all'
  currentFamily.value = 'all'
  currentPage.value = 1
}

// 筛选/分类变化 → 回到第 1 页
watch([searchKeyword, salaryVal, workModeVal, currentFamily], () => {
  currentPage.value = 1
})
watch(totalPages, (t) => {
  if (currentPage.value > t) currentPage.value = t
})
</script>
<style scoped>
.job-open-roles {
  min-height: 100vh;
  background-color: #0b101f;
  color: #fff;
  padding: 0px 40px;
}
.page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 32px;
}
.en-subtitle {
  color: #687094;
  font-size: 14px;
  letter-spacing: 2px;
}
.main-title {
  font-size: 20px;
  font-weight: bold;
  margin:8px 0;
}
.desc-en {
  color:#687094;
  font-size:16px;
  letter-spacing:1px;
}
.header-right-tip {
  max-width:420px;
  color:#949cb8;
  line-height:1.6;
  font-size:15px;
}
.filter-bar {
  display:flex;
  gap:16px;
  margin-bottom:24px;
  align-items:stretch;
}
.search-input {
  flex:1;
  height:56px;
  background:#171b2b;
  border:1px solid #2b3147;
  border-radius:10px;
  color:#fff;
  padding:0 20px;
  font-size:15px;
}
.search-input::placeholder {
  color:#82899f;
}
.search-input:focus {
  outline:none;
  border-color:#28e0ff;
}
.select-wrap {
  min-width:260px;
}
.filter-select {
  width:100%;
  height:56px;
  background:#171b2b;
  border:1px solid #2b3147;
  border-radius:10px;
  color:#fff;
  padding:0 20px;
  font-size:15px;
  appearance:none;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' fill='%23999'%3E%3Cpath d='M0 0l6 6 6‑6z'/%3E%3C/svg%3E");
  background-repeat:no-repeat;
  background-position:right 16px center;
}
.filter-select:focus {
  outline:none;
  border-color:#28e0ff;
}
.btn-clear{
  height:56px;
  padding:0 20px;
  background:#374151;
  border:1px solid #4b5563;
  border-radius:10px;
  color:#fff;
  font-size:15px;
  cursor:pointer;
  white-space:nowrap;
}
.btn-clear:hover{
  background:#4b5563;
}
.main-body {
  display:flex;
  gap:24px;
  margin-bottom: 3rem;
}
.sidebar {
  width:280px;
}
.sidebar-title {
  font-size:14px;
  color:#687094;
  letter-spacing:1px;
  margin-bottom:12px;
}
.family-item {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:14px 16px;
  border-radius:8px;
  cursor:pointer;
  margin-bottom:6px;
  background:#14192c;
}
.family-item.active {
  background:#1f2742;
  border-left:3px solid #fff;
}
.family-item .label {
  font-size:16px;
}
.family-item .count {
  color:#a0a8c2;
}
.job-content {
  flex:1;
  min-width: 0
}
.match-text {
  color:#8892b0;
  margin-bottom:20px;
}
.match-text .num {
  color:#28e0ff;
  font-size:20px;
  font-weight:bold;
}
.card-grid {
  display:grid;
  grid-template-columns: repeat(auto-fill, minmax(340px,1fr));
  gap:20px;
}
.job-card {
  background:#14192c;
  border:1px solid #2b3147;
  border-radius:12px;
  padding:24px;
  border-left:3px solid #28e0ff;
}
.job-name {
  font-size:20px;
  margin:0 0 16px;
}
.card-tags-row1 {
  display:flex;
  gap:10px;
  margin-bottom:12px;
  flex-wrap:wrap;
}
.tag-salary {
  color:#b87bff;
  font-size:17px;
  font-weight:bold;
}
.tag-mode {
  border:1px solid #28e0ff;
  color:#28e0ff;
  padding:4px 10px;
  border-radius:6px;
  font-size:13px;
}
.tag-cat {
  background:#20263b;
  color:#b0b8d4;
  padding:4px 10px;
  border-radius:6px;
  font-size:13px;
}
.card-buttons {
  display:flex;
  gap:12px;
  margin-top:24px;
}
.btn-detail {
  flex:1;
  height:48px;
  background:transparent;
  border:1px solid #28e0ff;
  color:#28e0ff;
  border-radius:10px;
  font-size:15px;
  cursor:pointer;
}
.btn-apply {
  flex:1;
  height:48px;
  background:#28e0ff;
  border:none;
  color:#0b101f;
  border-radius:10px;
  font-size:15px;
  font-weight:bold;
  cursor:pointer;
}
/* 弹窗样式 */
.modal-mask {
  position: fixed;
  inset: 0;
  background-color: rgba(0,0,0,0.75);
  display:flex;
  align-items:center;
  justify-content:center;
  z-index:999;
  padding:20px;
}
.modal-wrap {
  width: 60%;
  max-width:100%;
  max-height:85vh;
  background:#14192c;
  border-radius:14px;
  border:1px solid #2b3147;
  display:flex;
  flex-direction:column;
  overflow:hidden;
}
.modal-header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:24px 28px 12px;
}
.modal-header h2 {
  margin:0;
  font-size:22px;
}
/* 坐班标签差异化颜色 */
.tag-mode:contains("On‑site"){
  border-color:#ff6b77;
  color:#ff6b77;
}

.modal-close {
  background:transparent;
  border:none;
  color:#fff;
  font-size:22px;
  cursor:pointer;
}
.modal-tags {
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  padding:0 28px 16px;
}
.modal-body {
  flex:1;
  overflow-y:auto;
  padding:0 28px 20px;
}
.jd-block h4 {
  font-size:16px;
  margin:16px 0 8px;
  color:#28e0ff;
}
.jd-content {
  color:#d0d8f0;
  white-space: pre-line;
  line-height: 1.75;
  position: relative;
  padding-left: 16px;
}
.modal-footer {
  display:flex;
  gap:14px;
  padding:16px 28px 24px;
  border-top:1px solid #2b3147;
}
.modal-btn-cancel {
  flex:1;
  height:46px;
  background:transparent;
  border:1px solid #555b78;
  color:#c0c8e2;
  border-radius:10px;
  cursor:pointer;
}
.modal-btn-apply {
  flex:1;
  height:46px;
  background:#28e0ff;
  border:none;
  color:#0b101f;
  border-radius:10px;
  font-weight:bold;
  cursor:pointer;
}
/* ========== 移动端适配 ========== */
@media (max-width: 1024px) {
  .job-open-roles { padding: 24px; }
  .page-header {
    flex-direction: column;
    gap: 12px;
    margin-bottom: 20px;
  }
  .header-right-tip { max-width: 100%; font-size: 14px; }
  .filter-bar { flex-wrap: wrap; }
  .select-wrap { min-width: 0; flex: 1; }
}
@media (max-width: 768px) {
  .job-open-roles { padding: 20px 16px; }
  /* 标题区 */
  .main-title { font-size: 18px; }
  .desc-en { font-size: 12px; }
  .en-subtitle { font-size: 12px; }
  /* 筛选栏竖向堆叠 */
  .filter-bar {
    flex-direction: column;
    gap: 10px;
  }
  .search-input { height: 46px; width: 100%; font-size: 14px; }
  .filter-select { height: 46px; font-size: 14px; }
  .select-wrap { width: 100%; min-width: 0; }
  .btn-clear{
    width:100%;
    height:46px;
  }
  /* 主体：侧栏改为横向滚动 */
  .main-body {
    flex-direction: column;
    gap: 16px;
  }
  .sidebar {
    width: 100%;
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding-bottom: 6px;
    -webkit-overflow-scrolling: touch;
  }
  .sidebar::-webkit-scrollbar { height: 4px; }
  .sidebar::-webkit-scrollbar-thumb { background: #2b3147; border-radius: 2px; }
  .sidebar-title {
    display: none; /* 隐藏 JOB FAMILIES 小标题 */
  }
  .family-item {
    flex: 0 0 auto;           /* 不收缩 */
    margin-bottom: 0;
    padding: 10px 14px;
    white-space: nowrap;
    font-size: 13px;
  }
  .family-item.active {
    border-left: none;
    border-bottom: 2px solid #28e0ff;
    background: #1f2742;
  }
  /* 卡片列表 */
  .card-grid {
    grid-template-columns: 1fr !important;
    gap: 14px;
  }
  .job-card { padding: 18px; }
  .job-name { font-size: 17px; margin-bottom: 12px; }
  .card-tags-row1 { gap: 8px; margin-bottom: 10px; }
  .tag-salary { font-size: 15px; }
  .tag-mode, .tag-cat { font-size: 11px; padding: 3px 8px; }
  .card-buttons { gap: 10px; margin-top: 16px; }
  .btn-detail, .btn-apply { height: 42px; font-size: 14px; }
  /* 弹窗适配 */
  .modal-mask { padding: 12px; }
  .modal-wrap {
    width: 100%;
    max-height: 88vh;
    border-radius: 12px;
  }
  .modal-header { padding: 16px 16px 8px; }
  .modal-header h2 { font-size: 17px; }
  .modal-tags { padding: 0 16px 12px; gap: 8px; }
  .modal-body { padding: 0 16px 16px; }
  .jd-content { font-size: 14px; line-height: 1.7; padding-left: 0; }
  .modal-footer { padding: 12px 16px 16px; gap: 10px; }
  .modal-btn-cancel, .modal-btn-apply { height: 42px; font-size: 14px; }
}
@media (max-width: 400px) {
  .match-text { font-size: 13px; }
  .job-card { padding: 14px; }
}
/* ========== 分页 ========== */
.pagination {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 32px;
  padding-top: 24px;
  border-top: 1px solid #2b3147;
}
.page-btn {
  min-width: 40px;
  height: 38px;
  padding: 0 12px;
  background: #171b2b;
  border: 1px solid #2b3147;
  border-radius: 8px;
  color: #cbd5e1;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}
.page-btn:hover:not(:disabled) {
  border-color: #28e0ff;
  color: #28e0ff;
}
.page-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.num-btn.active {
  background: #28e0ff;
  border-color: #28e0ff;
  color: #0b101f;
  font-weight: bold;
}
.go-btn {
  background: transparent;
  color: #28e0ff;
  border-color: #28e0ff;
}
.page-jump {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: #949cb8;
  font-size: 14px;
  margin-left: 8px;
}
.jump-input {
  width: 56px;
  height: 38px;
  background: #171b2b;
  border: 1px solid #2b3147;
  border-radius: 8px;
  color: #fff;
  text-align: center;
  font-size: 14px;
  padding: 0 4px;
}
.jump-input:focus {
  outline: none;
  border-color: #28e0ff;
}
/* 隐藏 number 输入框上下箭头 */
.jump-input::-webkit-outer-spin-button,
.jump-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
.jump-input {
  -moz-appearance: textfield;
}
.page-total {
  color: #687094;
  font-size: 13px;
  margin-left: 8px;
}
/* 移动端 */
@media (max-width: 768px) {
  .pagination {
    gap: 6px;
    margin-top: 24px;
    padding-top: 18px;
  }
  .page-btn {
    min-width: 34px;
    height: 34px;
    padding: 0 10px;
    font-size: 13px;
  }
  .jump-input {
    width: 48px;
    height: 34px;
    font-size: 13px;
  }
  .page-jump { font-size: 13px; margin-left: 4px; }
  .page-total {
    width: 100%;
    text-align: center;
    margin-left: 0;
    margin-top: 6px;
    order: 99;
  }
}
@media (max-width: 400px) {
  .page-btn { min-width: 30px; height: 32px; padding: 0 8px; }
  .num-btn { display: none; }        /* 极窄屏隐藏数字页，仅保留 首页/上下页/尾页/跳转 */
  .num-btn.active { display: inline-block; }
}
</style>
