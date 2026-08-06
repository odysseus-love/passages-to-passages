<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>✍ 个人文章文库</title>
    <style>
        *{
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body{
            font-family: system-ui,"Microsoft YaHei",sans-serif;
            color: #2c3e50;
            min-height: 100vh;
            background: linear-gradient(120deg, #f6f9ff 0%, #eef4fc 50%, #f3f7ff 100%);
            position: relative;
            overflow-x: hidden;
            display:flex;
        }
        body::before,body::after{
            content:"";
            position: fixed;
            width: 180px;
            height: 180px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(165,200,240,0.22) 0%, transparent 70%);
            z-index: -1;
            animation: breathe 8s ease-in-out infinite;
        }
        body::before{
            top: -60px;
            left: -60px;
        }
        body::after{
            bottom: -80px;
            right: -40px;
            animation-delay: -4s;
        }
        @keyframes breathe {
            0%{transform: scale(1);opacity:0.4;}
            50%{transform: scale(1.2);opacity:0.7;}
            100%{transform: scale(1);opacity:0.4;}
        }
        /* 右上角个人主页按钮 */
        .header-top{
            position:fixed;
            top:16px;
            right:24px;
            z-index:90;
        }
        .user-home-btn{
            padding:8px 16px;
            border-radius:24px;
            border:none;
            background:#407cc7;
            color:white;
            cursor:pointer;
            font-size:14px;
        }
        .user-home-btn:hover{
            background:#2e65a8;
        }
        /* 【修改】个人主页改为全屏弹窗 */
        .home-mask{
            position:fixed;
            top:0;
            left:0;
            width:100vw;
            height:100vh;
            background:#ffffff;
            z-index:100;
            display:none;
            padding:30px;
            overflow-y:auto;
        }
        .home-head{
            display:flex;
            justify-content:space-between;
            align-items:center;
            margin-bottom:20px;
        }
        .home-title{
            font-size:26px;
            font-weight:500;
        }
        .close-home{
            cursor:pointer;
            font-size:28px;
            color:#888;
        }
        .stat-row{
            display:flex;
            gap:16px;
            margin-bottom:24px;
            max-width:800px;
        }
        .stat-card{
            flex:1;
            text-align:center;
            background:#f0f5fc;
            border-radius:12px;
            padding:16px 8px;
        }
        .stat-num{
            font-size:26px;
            font-weight:bold;
            color:#3672c9;
        }
        .stat-text{
            font-size:14px;
            color:#555;
            margin-top:6px;
        }
        /* 双栏容器 */
        .home‑two‑col{
            display:flex;
            gap:24px;
            width:100%;
        }
        .home‑col{
            flex:1;
        }
        .home-block-title{
            font-size:19px;
            margin-bottom:12px;
            padding-bottom:8px;
            border-bottom:1px solid #e4e9f1;
        }
        .mini-article-item{
            padding:12px;
            background:#f7f9fc;
            border-radius:8px;
            margin:8px 0;
            cursor:pointer;
        }
        .mini-title{
            font-weight:500;
        }
        .mini-info{
            font-size:13px;
            color:#666;
            margin-top:4px;
        }
        /* 侧边栏 */
        .sidebar{
            width:240px;
            min-width:240px;
            padding:40px 16px;
        }
        .sidebar-card{
            background:rgba(255,255,255,0.65);
            backdrop-filter: blur(10px);
            border:1px solid rgba(255,255,255,0.7);
            border-radius:14px;
            padding:22px;
            box-shadow: 0 3px 12px rgba(44,62,80,0.06);
            position:sticky;
            top:40px;
        }
        .sidebar-title{
            font-size:18px;
            font-weight:500;
            margin-bottom:20px;
            letter-spacing:1px;
        }
        /* 折叠导航样式 */
        .nav-top-item{
            padding:9px 10px;
            margin:4px 0;
            border-radius:8px;
            cursor:pointer;
            display:flex;
            justify-content:space-between;
            align-items:center;
            font-size:14.5px;
        }
        .nav-top-item:hover{
            background:rgba(100,160,230,0.16);
            color:#255b9c;
        }
        .nav-child-wrap{
            overflow:hidden;
            height:0;
            transition:0.25s ease‑out;
            padding-left:12px;
        }
        .nav-child-wrap.open{
            height:260px;
        }
        .nav-item{
            padding:7px 10px;
            margin:4px 0;
            border-radius:8px;
            cursor:pointer;
            transition:0.2s;
            font-size:14.5px;
        }
        .nav-item:hover{
            background:rgba(100,160,230,0.16);
            color:#255b9c;
        }
        .nav-item.active{
            background:rgba(82,140,217,0.22);
            color:#255b9c;
            font-weight:500;
        }

        /* 主区域 */
        .main-container{
            flex:1;
            max-width:920px;
            padding:40px 20px;
        }
        .search-area{
            text-align: center;
            margin-bottom: 20px;
            position:relative;
        }
        h1{
            margin-bottom: 24px;
            font-weight: 500;
            letter-spacing: 2px;
            color:#2c3e50;
        }
        #search-input{
            width: 70%;
            padding: 12px 16px;
            font-size:16px;
            border:1px solid #cbd8e8;
            border-radius:10px;
            background:rgba(255,255,255,0.75);
        }
        #search-input:focus{
            outline: none;
            border-color:#528cd9;
            box-shadow:0 0 0 3px rgba(82,140,217,0.15);
        }
        #search-btn{
            padding:12px 22px;
            font-size:16px;
            margin-left:8px;
            border:none;
            background:#407cc7;
            color:white;
            border-radius:10px;
            cursor:pointer;
        }
        #search-btn:hover{
            background:#2e65a8;
        }
        #addArticleBtn{
            margin-left:10px;
            padding:12px 22px;
            font-size:16px;
            border:none;
            background:#289b52;
            color:white;
            border-radius:10px;
            cursor:pointer;
        }
        #addArticleBtn:hover{
            background:#1f7d42;
        }

        /* 搜索下拉弹窗（点击输入框才显示） */
        .search-dropdown{
            width:70%;
            margin:0 auto;
            background:#ffffff;
            border-radius:0 0 12px 12px;
            padding:16px 20px;
            box-shadow:0 6px 14px rgba(0,0,0,0.08);
            display:none;
            text-align:left;
        }
        .hint-title{
            font-size:14px;
            color:#54667a;
            margin-bottom:8px;
        }
        .quick-tag,.history-word{
            display:inline-block;
            padding:5px 11px;
            border-radius:18px;
            font-size:14px;
            margin:0 6px 7px 0;
            cursor:pointer;
        }
        .quick-tag{
            background:rgba(100,160,230,0.16);
            color:#255b9c;
        }
        .history-word{
            background:rgba(130,145,160,0.12);
            color:#3d4c5c;
        }

        /* 每日一言卡片 */
        .daily_sentence_box{
            max-width:78%;
            margin:8px auto 32px;
            border:1px solid rgba(255,255,255,0.6);
            border-radius:14px;
            padding:20px;
            background:rgba(255,255,255,0.65);
            backdrop-filter: blur(10px);
        }
        .daily-title{
            font-size:15px;
            color:#54667a;
            margin-bottom:10px;
            display:flex;
            justify-content:space-between;
            align-items:center;
        }
        .edit‑sentence{
            font-size:13px;
            cursor:pointer;
            color:#407cc7;
        }
        .daily-text{
            font-size:16px;
            color:#333;
            font-style:italic;
        }

        /* 文章卡片（首页卡片隐藏点赞阅读） */
        .article-item{
            border:1px solid rgba(255,255,255,0.7);
            border-radius:14px;
            padding:26px;
            margin-bottom:22px;
            background:rgba(255,255,255,0.62);
            backdrop-filter: blur(8px);
            transition:0.3s ease;
        }
        .article-item:hover{
            transform: translateY(-4px);
            box-shadow:0 8px 22px rgba(44,62,80,0.09);
        }
        .article-title{
            font-size:20px;
            margin-bottom:10px;
            cursor:pointer;
            color:#3672c9;
        }
        .article-title:hover{
            text-decoration: underline;
        }
        .article-tag{
            display:inline-block;
            background:rgba(230,160,90,0.18);
            color:#b46c2c;
            padding:4px 10px;
            border-radius:16px;
            font-size:13px;
            margin-right:6px;
            margin-bottom:8px;
        }
        .article-preview{
            margin-top:12px;
            color:#555;
            display:-webkit-box;
            -webkit-line-clamp:3;
            -webkit-box-orient:vertical;
            overflow:hidden;
        }
        .empty-tip{
            text-align:center;
            color:#777;
            font-size:17px;
            margin-top:60px;
        }

        /* 弹窗遮罩 */
        .modal-mask{
            position: fixed;
            top:0;
            left:0;
            width:100%;
            height:100%;
            background:rgba(0,0,0,0.42);
            display:none;
            align-items:center;
            justify-content:center;
            z-index:99;
        }
        .modal-box{
            background:#fff;
            width:100vw;
            height:100vh;
            border-radius:0;
            padding:60px 120px;
            overflow-y:auto;
            transition: all 0.3s ease;
        }
        .modal-title{
            font-size:26px;
            margin-bottom:12px;
            color:#2c3e50;
        }
        .modal-tags{
            margin-bottom:12px;
        }
        .article-read-like-info{
            display:flex;
            gap:20px;
            font-size:15px;
            color:#555;
            margin-bottom:20px;
        }
        .modal-content{
            white-space: pre-line;
            font-size:17px;
            color:#333;
            line-height:1.8;
            margin-bottom:30px;
        }
        .modal-content img{
            max-width:100%;
            border-radius:8px;
            margin:10px 0;
        }
        .article‑operate{
            display:flex;
            gap:14px;
            margin-bottom:40px;
        }
        .operate‑edit{
            padding:8px 18px;
            border:none;
            background:#348ede;
            color:white;
            border-radius:8px;
            cursor:pointer;
        }
        .operate‑del{
            padding:8px 18px;
            border:none;
            background:#dd4444;
            color:white;
            border-radius:8px;
            cursor:pointer;
        }
        .like-article-btn{
            padding:8px 18px;
            border:none;
            background:#ff8888;
            color:white;
            border-radius:8px;
            cursor:pointer;
        }

        /* 新增/编辑文章全屏弹窗 */
        .add-modal{
            width:100vw;
            height:100vh;
            border-radius:0;
            padding:60px 120px;
            overflow‑y:auto;
        }
        .form-row{
            margin-bottom:16px;
        }
        .form-row label{
            display:block;
            margin-bottom:6px;
            font-weight:500;
        }
        .form-input,.form-textarea,.form-select{
            width:100%;
            border:1px solid #cbd8e8;
            border-radius:8px;
            padding:10px 12px;
            font-size:15px;
        }
        .form-textarea{
            min-height:220px;
            resize:vertical;
        }
        .form-hint{
            font-size:13px;
            color:#777;
            margin-top:4px;
        }
        .other-input-wrap{
            margin-top:10px;
            display:none;
        }
        .btn-group{
            display:flex;
            gap:12px;
            justify-content:flex-end;
            margin-top:20px;
        }
        .btn-save{
            background:#289b52;
            color:#fff;
            border:none;
            padding:9px 20px;
            border-radius:8px;
            cursor:pointer;
        }
        .btn-cancel{
            background:#888;
            color:#fff;
            border:none;
            padding:9px 20px;
            border-radius:8px;
            cursor:pointer;
        }

        /* 图片上传区域 */
        .upload-img-wrap{
            display:flex;
            gap:10px;
            align-items:center;
            margin:10px 0;
        }
        .upload-btn{
            padding:8px 14px;
            background:#407cc7;
            color:white;
            border-radius:6px;
            cursor:pointer;
        }
        .preview-box{
            display:flex;
            gap:8px;
            flex-wrap:wrap;
            margin:12px 0;
        }
        .preview-item{
            width:100px;
            height:100px;
            border-radius:6px;
            overflow:hidden;
            position:relative;
            cursor:pointer;
        }
        .preview-item img{
            width:100%;
            height:100%;
            object-fit:cover;
        }
        .preview-item .del-preview{
            position:absolute;
            top:2px;
            right:4px;
            color:#fff;
            font-weight:bold;
            cursor:pointer;
        }

        /* 评论区样式 */
        .comment-area{
            border-top:1px solid #e2e8f0;
            padding-top:30px;
        }
        .comment-area h3{
            margin-bottom:16px;
        }
        .input-row{
            display:flex;
            gap:10px;
            margin-bottom:20px;
        }
        .comment-input{
            flex:1;
            padding:10px 14px;
            border:1px solid #cbd8e8;
            border-radius:8px;
            font-size:15px;
        }
        .send-comment{
            padding:0 18px;
            border:none;
            background:#407cc7;
            color:#fff;
            border-radius:8px;
            cursor:pointer;
        }
        .comment-item{
            padding:14px;
            background:#f7f9fc;
            border-radius:10px;
            margin-bottom:12px;
        }
        .comment-text{
            margin:6px 0 10px;
        }
        .comment-operate{
            display:flex;
            gap:16px;
            font-size:14px;
            flex-wrap: wrap;
        }
        .like-btn,.reply-btn,.edit-btn,.del-btn{
            cursor:pointer;
        }
        .like-btn,.reply-btn{
            color:#407cc7;
        }
        .edit-btn{
            color:#289b52;
        }
        .del-btn{
            color:#dd4444;
        }
        /* 回复评论缩进 */
        .reply-wrap{
            margin-left:24px;
            margin-top:10px;
            border-left:2px solid #d8e3f2;
            padding-left:14px;
        }
        .reply-input-box{
            display:flex;
            gap:8px;
            margin-top:10px;
        }
        .reply-input{
            flex:1;
            padding:8px 12px;
            border:1px solid #cbd8e8;
            border-radius:6px;
        }
        .submit-reply{
            padding:0 12px;
            border:none;
            background:#54667a;
            color:white;
            border-radius:6px;
            cursor:pointer;
        }
        .edit-input-box{
            margin:8px 0;
            display:flex;
            gap:8px;
        }
        .edit-input{
            flex:1;
            padding:8px 12px;
            border:1px solid #cbd8e8;
            border-radius:6px;
        }
        .confirm-edit{
            padding:0 12px;
            border:none;
            background:#289b52;
            color:#fff;
            border-radius:6px;
            cursor:pointer;
        }

        /* 移动端适配 */
        @media(max-width:820px){
            body{
                flex-direction:column;
            }
            .sidebar{
                width:100%;
                padding:20px;
            }
            .sidebar-card{
                position:static;
            }
            .modal-box,.add-modal{
                padding:40px 24px;
            }
            .home‑two‑col{
                flex-direction:column;
            }
        }
    </style>
</head>
<body>
    <!--右上角个人主页按钮-->
    <div class="header-top">
        <button class="user-home-btn" id="openHomeBtn">👤 个人主页</button>
    </div>
    <!--个人主页【全屏修改 + 左右双栏】-->
    <div class="home-mask" id="homeMask">
        <div class="home-head">
            <div class="home-title">我的作品主页</div>
            <span class="close-home" id="closeHomeBtn">×</span>
        </div>
        <div class="stat-row">
            <div class="stat-card">
                <div class="stat-num" id="totalRead">0</div>
                <div class="stat-text">作品总阅读量</div>
            </div>
            <div class="stat-card">
                <div class="stat-num" id="totalLike">0</div>
                <div class="stat-text">作品总点赞量</div>
            </div>
            <div class="stat-card">
                <div class="stat-num" id="workCount">0</div>
                <div class="stat-text">已发布文章</div>
            </div>
        </div>
        <!--左右两栏容器-->
        <div class="home‑two‑col">
            <div class="home‑col">
                <div class="home-block-title">我发布的全部作品</div>
                <div id="myWorkList"></div>
            </div>
            <div class="home‑col">
                <div class="home-block-title">我点赞过的文章</div>
                <div id="likedArticleList"></div>
            </div>
        </div>
    </div>

    <div class="sidebar">
        <div class="sidebar-card">
            <div class="sidebar-title">📂 文稿分类导航</div>
            <div class="nav-item" data-filter="all">全部文稿</div>

            <!--中文折叠菜单-->
            <div class="nav-top-item" id="cnToggle">
                <span>中文文稿</span>
                <span>▼</span>
            </div>
            <div class="nav-child-wrap" id="cnChild">
                <div class="nav-item" data-filter="随笔">随笔</div>
                <div class="nav-item" data-filter="小说">小说</div>
                <div class="nav-item" data-filter="戏剧">戏剧</div>
                <div class="nav-item" data-filter="议论文">议论文</div>
                <div class="nav-item" data-filter="诗歌">诗歌</div>
                <div class="nav-item" data-filter="说明文">说明文</div>
                <div class="nav-item" data-filter="其他">其他</div>
            </div>

            <!--英文折叠菜单-->
            <div class="nav-top-item" id="enToggle">
                <span>英文文稿</span>
                <span>▼</span>
            </div>
            <div class="nav-child-wrap" id="enChild">
                <div class="nav-item" data-filter="Essay">Essay</div>
                <div class="nav-item" data-filter="Story">Story</div>
                <div class="nav-item" data-filter="Poem">Poem</div>
                <div class="nav-item" data-filter="Drama">Drama</div>
                <div class="nav-item" data-filter="Argumentative">Argumentative Writing</div>
                <div class="nav-item" data-filter="Informational Text">Informational Text</div>
                <div class="nav-item" data-filter="other">other</div>
            </div>
        </div>
    </div>

    <div class="main-container">
        <div class="search-area">
            <h1>✍ 个人文章文库</h1>
            <input id="search-input" placeholder="输入标签关键词搜索文章...">
            <button id="search-btn">搜索</button>
            <button id="addArticleBtn">➕ 添加新文章</button>
            <!--搜索下拉弹窗：只有搜索框聚焦才显示-->
            <div class="search-dropdown" id="searchDropdown">
                <div class="hint-title">🏷 常用标签：</div>
                <div id="quickTags"></div>
                <div class="hint-title" style="margin-top:12px;">🕐 搜索历史：</div>
                <div id="searchHistory"></div>
            </div>
        </div>

        <!-- 每日一言板块 -->
        <div class="daily_sentence_box">
            <div class="daily-title">
                <span>✨ 每日一言</span>
                <span class="edit‑sentence" id="editSentenceBtn">点击编辑文案</span>
            </div>
            <div class="daily-text" id="dailySentenceText"></div>
        </div>

        <div id="article-list"></div>
    </div>

    <!-- 阅读弹窗 -->
    <div class="modal-mask" id="modal">
        <div class="modal-box" id="modalBox">
            <h2 class="modal-title" id="modal-title"></h2>
            <div class="modal-tags" id="modal-tags"></div>
            <div class="article-read-like-info">
                <span>👁阅读：<span id="readCount">0</span></span>
                <span>❤️文章点赞：<span id="artLikeCount">0</span></span>
            </div>
            <div class="modal-content" id="modal-content"></div>
            <div class="article‑operate">
                <button class="operate‑edit" id="editArticleBtn">编辑文章</button>
                <button class="operate‑del" id="delArticleBtn">删除文章</button>
                <button class="like-article-btn" id="likeArticleBtn">❤️点赞该文章</button>
            </div>

            <!-- 评论区域 -->
            <div class="comment-area">
                <h3>评论区</h3>
                <div class="input-row">
                    <input class="comment-input" id="mainCommentInput" placeholder="写下你的评论...">
                    <button class="send-comment" id="sendMainComment">发送</button>
                </div>
                <div id="commentList"></div>
            </div>
        </div>
    </div>

    <!-- 添加&编辑文章全屏弹窗 -->
    <div class="modal-mask" id="addModalMask">
        <div class="modal-box add-modal">
            <h2 id="editorTitle">撰写新文章</h2>
            <div class="form-row">
                <label>文章标题</label>
                <input class="form-input" id="artTitle" placeholder="输入文章标题">
            </div>
            <div class="form-row">
                <label>文章分类</label>
                <select class="form-select" id="artCategorySelect">
                    <option value="随笔">随笔</option>
                    <option value="小说">小说</option>
                    <option value="戏剧">戏剧</option>
                    <option value="议论文">议论文</option>
                    <option value="诗歌">诗歌</option>
                    <option value="说明文">说明文</option>
                    <option value="其他">其他</option>
                    <option value="Essay">Essay</option>
                    <option value="Story">Story</option>
                    <option value="Poem">Poem</option>
                    <option value="Drama">Drama</option>
                    <option value="Argumentative">Argumentative Writing</option>
                    <option value="Informational Text">Informational Text</option>
                    <option value="other">other</option>
                </select>
                <div class="other-input-wrap" id="otherInputWrap">
                    <input class="form-input" id="artCustomCategory" placeholder="输入自定义分类名称">
                </div>
            </div>
            <div class="form-row">
                <label>标签（多个标签用英文逗号隔开，例：夏天,读书,感悟）</label>
                <input class="form-input" id="artTags" placeholder="标签1,标签2">
            </div>

            <!--图片上传模块-->
            <div class="form-row">
                <label>插入文章配图（点击预览图片即可插入光标位置）</label>
                <div class="upload-img-wrap">
                    <label class="upload-btn">选择图片
                        <input type="file" id="imgUpload" accept="image/*" hidden multiple>
                    </label>
                </div>
                <div class="preview-box" id="previewBox"></div>
            </div>

            <div class="form-row">
                <label>文章内容</label>
                <textarea class="form-textarea" id="artContent" placeholder="在这里写文章内容..."></textarea>
            </div>
            <div class="btn-group">
                <button class="btn-cancel" id="cancelAdd">取消</button>
                <button class="btn-save" id="saveNewArticle">保存文章</button>
            </div>
        </div>
    </div>

<script>
// 安全数字兜底函数，解决NaN问题
function safeNum(val){
    const n = Number(val);
    return isNaN(n) ? 0 : n;
}

//内置初始文章
const defaultArticles = [
    {
        id:"art_001",
        title: "初中生（鲁迅版）",
        category:"随笔",
        content: `我大抵确实是上过这初中的。
我翻开青春一查，这青春没有年代，歪歪斜斜的每页上都写着 “拼搏未来” 几个字。我横竖睡不着，仔细看了半夜，才从字缝里看出字来，满本都写着两个字 ——秩序。
他们给了我一篇文章，让我阅读、让我理解，可我怎么写都跳不出标准答案的囚笼里。他们给了我一个作文题，让我表达、让我思考，但我怎么想都须得披上八股的衣衫，方得老师的青睐。他们说一种情感，若发生在正确的时序之前，便被冠以 “早” 字，早即是罪。
于是生理上的相吸，最自然的心动，都成了需要被公开展示、消毒切除的病灶，就像是犯下了十恶不赦的罪孽。
但到底是谁生了病，却又难以言说了。
他们说早读要大声整齐，仿佛一场声音的劳动，不追求理解与沉思，只考核音量与忠诚。当百十个喉咙发出轰鸣，率先蒸发的却是思想。你会看见青筋暴起的脖颈、空洞的眼神、机械开合的嘴唇。
这不是求知，而是通过消耗声带与清晨，来表演一种名为 “勤奋” 的虔诚。`,
        tags: ["仿写"],
        readNum:0,
        likeNum:0
    },
    {
        id:"art_002",
        title: "偶尔思绪万千，偶尔停在某天",
        category:"诗歌",
        content: `人为什么不能活在过去
我爱的人与爱我的人都在那里
从此天南海北
我再也回不到最爱的人身边了`,
        tags: ["思念"],
        readNum:0,
        likeNum:0
    },
];

let articles = [];
//用户点赞过的文章id数组
let likedArticleIds = [];
//固定全部内置分类
const builtInCats = ["随笔","小说","戏剧","议论文","诗歌","说明文","其他","Essay","Story","Poem","Drama","Argumentative","Informational Text","other"];
const MAX_HISTORY = 5;
let currentFilter = "all";
let modalOpenFlag = false;
let homeOpenFlag = false; //【新增】主页弹窗开启标记
let currentArticle = null;
let commentData = [];
let editMode = false;
let editingId = "";
//标记编辑弹窗是否开启
let articleEditorOpen = false;
// 图片base64数组
let imgBase64List = [];

const listDom = document.getElementById("article-list");
const inputDom = document.getElementById("search-input");
const btnDom = document.getElementById("search-btn");
const modal = document.getElementById("modal");
const modalTitle = document.getElementById("modal-title");
const modalTags = document.getElementById("modal-tags");
const modalContent = document.getElementById("modal-content");
const quickTagsBox = document.getElementById("quickTags");
const historyBox = document.getElementById("searchHistory");
const navItems = document.querySelectorAll(".nav-item");
const commentListDom = document.getElementById("commentList");
const mainCommentInput = document.getElementById("mainCommentInput");
const sendMainCommentBtn = document.getElementById("sendMainComment");
const searchDropdown = document.getElementById("searchDropdown");

//图片上传相关DOM
const imgUpload = document.getElementById("imgUpload");
const previewBox = document.getElementById("previewBox");

//折叠按钮
const cnToggle = document.getElementById("cnToggle");
const cnChild = document.getElementById("cnChild");
const enToggle = document.getElementById("enToggle");
const enChild = document.getElementById("enChild");

cnToggle.onclick = function(){
    cnChild.classList.toggle("open");
    this.querySelector("span:last‑child").innerText = cnChild.classList.contains("open") ? "▲" : "▼";
}
enToggle.onclick = function(){
    enChild.classList.toggle("open");
    this.querySelector("span:last‑child").innerText = enChild.classList.contains("open") ? "▲" : "▼";
}

//====图片上传逻辑====
imgUpload.addEventListener("change",async function(e){
    const files = Array.from(e.target.files);
    for(let file of files){
        const reader = new FileReader();
        await new Promise(res=>{
            reader.onload = ev=>{
                imgBase64List.push(ev.target.result);
                renderImagePreview();
                res();
            }
            reader.readAsDataURL(file);
        })
    }
})

//渲染图片预览
function renderImagePreview(){
    previewBox.innerHTML = "";
    imgBase64List.forEach((src,index)=>{
        const div = document.createElement("div");
        div.className = "preview-item";
        div.innerHTML = `
            <img src="${src}">
            <span class="del-preview" data-idx="${index}">×</span>
        `;
        //点击图片插入到文本域光标
        div.querySelector("img").onclick = ()=>{
            insertImageToTextarea(src);
        }
        previewBox.appendChild(div);
    })
    //删除预览图片
    document.querySelectorAll(".del-preview").forEach(el=>{
        el.onclick = function(){
            const i = Number(this.dataset.idx);
            imgBase64List.splice(i,1);
            renderImagePreview();
        }
    })
}

//在textarea光标位置插入图片标签
function insertImageToTextarea(base64){
    const ta = document.getElementById("artContent");
    const start = ta.selectionStart;
    const end = ta.selectionEnd;
    const imgLabel = `\n<img src="${base64}">\n`;
    const text = ta.value;
    ta.value = text.substring(0,start)+imgLabel+text.substring(end);
    //移动光标
    ta.selectionStart = ta.selectionEnd = start + imgLabel.length;
    ta.focus();
}

//搜索框聚焦展示下拉标签弹窗
inputDom.addEventListener("focus",()=>{
    searchDropdown.style.display = "block";
    renderHintBox();
})
//点击页面别处关闭下拉
document.addEventListener("click",(e)=>{
    if(!inputDom.contains(e.target) && !searchDropdown.contains(e.target)){
        searchDropdown.style.display = "none";
    }
})

//每日一言本地存储
const sentenceTextDom = document.getElementById("dailySentenceText");
const editSentenceBtn = document.getElementById("editSentenceBtn");
function loadDailySentence(){
    const storage = localStorage.getItem("daily_sentence");
    sentenceTextDom.innerText = storage || "生活慢慢走，美好总会在不经意之间和你相逢";
}
editSentenceBtn.onclick = function(){
    const newWords = prompt("请输入今日文案",sentenceTextDom.innerText);
    if(newWords !== null && newWords.trim()!==''){
        localStorage.setItem("daily_sentence",newWords.trim());
        sentenceTextDom.innerText = newWords.trim();
    }
}

//新增文章弹窗DOM
const addArticleBtn = document.getElementById("addArticleBtn");
const addModalMask = document.getElementById("addModalMask");
const cancelAddBtn = document.getElementById("cancelAdd");
const saveNewArticleBtn = document.getElementById("saveNewArticle");
const artTitleInput = document.getElementById("artTitle");
const artCategorySelect = document.getElementById("artCategorySelect");
const artCustomCategory = document.getElementById("artCustomCategory");
const otherInputWrap = document.getElementById("otherInputWrap");
const artTagsInput = document.getElementById("artTags");
const artContentInput = document.getElementById("artContent");
const editorTitle = document.getElementById("editorTitle");
const editArticleBtn = document.getElementById("editArticleBtn");
const delArticleBtn = document.getElementById("delArticleBtn");
const likeArticleBtn = document.getElementById("likeArticleBtn");
const readCountDom = document.getElementById("readCount");
const artLikeCountDom = document.getElementById("artLikeCount");

//个人主页DOM
const openHomeBtn = document.getElementById("openHomeBtn");
const homeMask = document.getElementById("homeMask");
const closeHomeBtn = document.getElementById("closeHomeBtn");
const totalReadDom = document.getElementById("totalRead");
const totalLikeDom = document.getElementById("totalLike");
const workCountDom = document.getElementById("workCount");
const myWorkList = document.getElementById("myWorkList");
const likedArticleList = document.getElementById("likedArticleList");

//下拉框监听
artCategorySelect.addEventListener("change",function(){
    if(this.value === 'other'){
        otherInputWrap.style.display = 'block';
    }else{
        otherInputWrap.style.display = 'none';
    }
})

// ========== localStorage持久化工具函数 ==========
function loadArticles(){
    const local = localStorage.getItem("user_articles");
    if(local){
        articles = JSON.parse(local);
        // 兼容旧数据，缺失阅读、点赞字段强制初始化为0，根治NaN
        articles.forEach(item=>{
            item.readNum = safeNum(item.readNum);
            item.likeNum = safeNum(item.likeNum);
        })
    }else{
        articles = [...defaultArticles];
        saveArticles();
    }
}
function saveArticles(){
    localStorage.setItem("user_articles",JSON.stringify(articles));
}
//加载点赞记录
function loadLikedRecord(){
    const str = localStorage.getItem("liked_article_ids");
    likedArticleIds = str ? JSON.parse(str) : [];
}
function saveLikedRecord(){
    localStorage.setItem("liked_article_ids",JSON.stringify(likedArticleIds));
}

function getArticleComments(articleId){
    const storageStr = localStorage.getItem(`article_comments_${articleId}`);
    return storageStr ? JSON.parse(storageStr) : [];
}
function saveArticleComments(articleId,data){
    localStorage.setItem(`article_comments_${articleId}`,JSON.stringify(data));
}

//生成唯一ID
function genId(){
    return "art_"+Date.now()+"_"+Math.floor(Math.random()*1000);
}

//浏览器左上角返回按钮监听【重写，兼容主页弹窗】
history.pushState(null, null, location.href);
window.addEventListener('popstate', function(){
    //编辑器弹窗优先级最高
    if(articleEditorOpen){
        if(confirm("确定退出编辑？退出后内容不会保存")){
            closeAddModal();
        }else{
            history.pushState(null, null, location.href);
        }
        return;
    }
    //文章阅读弹窗
    if(modalOpenFlag){
        closeModal();
        return;
    }
    //个人主页弹窗
    if(homeOpenFlag){
        closeHomePage();
        return;
    }
});

//ESC关闭弹窗‑增加退出确认
document.addEventListener("keydown",e=>{
    if(e.key === "Escape"){
        if(addModalMask.style.display==="flex"){
            if(confirm("确定退出编辑？退出后内容不会保存")) closeAddModal();
        }
        if(modalOpenFlag) closeModal();
        if(homeOpenFlag) closeHomePage();
    }
})

function closeModal(){
    modal.style.display = "none";
    modalOpenFlag = false;
    commentData = [];
}

//打开文章
function openArticle(article){
    currentArticle = article;
    //阅读量+1，强制安全数值
    article.readNum = safeNum(article.readNum) + 1;
    saveArticles();

    modalTitle.innerText = article.title;
    modalTags.innerHTML = `<span style="margin-right:10px;font-size:14px;color:#555">分类：${escapeHtml(article.category)}</span>`;
    modalContent.innerHTML = article.content;
    readCountDom.innerText = safeNum(article.readNum);
    artLikeCountDom.innerText = safeNum(article.likeNum);

    modal.style.display = "flex";
    modalOpenFlag = true;
    history.pushState({modal:"open"}, "", window.location.href);
    commentData = getArticleComments(article.id);
    renderComment();
}

//编辑当前文章
editArticleBtn.onclick = function(){
    editMode = true;
    editingId = currentArticle.id;
    editorTitle.innerText = "修改文章";
    artTitleInput.value = currentArticle.title;

    //处理分类
    if(builtInCats.includes(currentArticle.category)){
        artCategorySelect.value = currentArticle.category;
        otherInputWrap.style.display = "none";
    }else{
        artCategorySelect.value = "other";
        otherInputWrap.style.display = "block";
        artCustomCategory.value = currentArticle.category;
    }

    artTagsInput.value = currentArticle.tags.join(",");
    artContentInput.value = currentArticle.content;
    //清空图片预览缓存
    imgBase64List = [];
    renderImagePreview();
    closeModal();
    openAddModal();
}

//删除当前文章
delArticleBtn.onclick = function(){
    if(confirm("确认删除该篇文章，删除之后无法恢复！")){
        const index = articles.findIndex(item=>item.id === currentArticle.id);
        articles.splice(index,1);
        saveArticles();
        //顺带清空该文章评论缓存
        localStorage.removeItem(`article_comments_${currentArticle.id}`);
        //移除点赞记录
        likedArticleIds = likedArticleIds.filter(id=>id!==currentArticle.id);
        saveLikedRecord();
        closeModal();
        renderFilterArticle();
    }
}
//文章点赞
likeArticleBtn.onclick = function(){
    const aid = currentArticle.id;
    if(likedArticleIds.includes(aid)){
        alert("你已经点赞过该文章");
        return;
    }
    currentArticle.likeNum = safeNum(currentArticle.likeNum) + 1;
    likedArticleIds.push(aid);
    saveArticles();
    saveLikedRecord();
    artLikeCountDom.innerText = safeNum(currentArticle.likeNum);
}

//渲染评论列表
function renderComment(){
    commentListDom.innerHTML = "";
    commentData.forEach((item,index)=>{
        let operateHtml = `<span class="like-btn" data-index="${index}">👍 ${safeNum(item.like)}</span>
        <span class="reply-btn" data-index="${index}">回复</span>`;
        if(item.isMine){
            operateHtml += `<span class="edit-btn" data-index="${index}">编辑</span>
            <span class="del-btn" data-index="${index}">删除</span>`;
        }

        let replyHtml = "";
        if(item.replies && item.replies.length>0){
            item.replies.forEach((r,replyIdx)=>{
                let replyOperate = "";
                if(r.isMine){
                    replyOperate = `<span class="edit-btn" data-index="${index}" data-reply="${replyIdx}">编辑</span>
                    <span class="del-btn" data-index="${index}" data-reply="${replyIdx}">删除</span>`;
                }
                replyHtml += `
                <div class="reply-wrap" data-parent="${index}" data-replyidx="${replyIdx}">
                    <strong>访客</strong>
                    <div class="comment-text">${escapeHtml(r.content)}</div>
                    <div class="comment-operate">
                        <span class="like-btn" data-index="${index}" data-reply="${replyIdx}">👍 ${safeNum(r.like)}</span>
                        ${replyOperate}
                    </div>
                </div>`;
            })
        }

        let html = `
        <div class="comment-item" data-index="${index}">
            <strong>访客</strong>
            <div class="comment-text">${escapeHtml(item.content)}</div>
            <div class="comment-operate">
                ${operateHtml}
            </div>
            <div class="reply-container">
                ${replyHtml}
            </div>
        </div>
        `;
        commentListDom.innerHTML += html;
    })
    bindCommentEvent();
}

//绑定点赞、回复、编辑、删除事件
function bindCommentEvent(){
    //点赞
    document.querySelectorAll(".like-btn").forEach(btn=>{
        btn.onclick = function(){
            let idx = this.dataset.index;
            let replyIdx = this.dataset.reply;
            if(replyIdx !== undefined){
                commentData[idx].replies[replyIdx].like = safeNum(commentData[idx].replies[replyIdx].like)+1;
            }else{
                commentData[idx].like = safeNum(commentData[idx].like)+1;
            }
            saveArticleComments(currentArticle.id,commentData);
            renderComment();
        }
    })

    //回复按钮
    document.querySelectorAll(".reply-btn").forEach(btn=>{
        btn.onclick = function(){
            let idx = this.dataset.index;
            const parentItem = this.closest(".comment-item");
            const replyContainer = parentItem.querySelector(".reply-container");
            replyContainer.innerHTML += `
                <div class="reply-input-box">
                    <input class="reply-input" placeholder="回复这条评论">
                    <button class="submit-reply" data-parent="${idx}">发送</button>
                </div>
            `;
            const submitBtn = replyContainer.querySelector(".submit-reply");
            submitBtn.onclick = function(){
                let parentId = this.dataset.parent;
                let text = this.parentElement.querySelector(".reply-input").value.trim();
                if(!text) return;
                if(!commentData[parentId].replies) commentData[parentId].replies = [];
                commentData[parentId].replies.push({
                    content:text,
                    like:0,
                    isMine:true
                });
                saveArticleComments(currentArticle.id,commentData);
                renderComment();
            }
        }
    })

    //删除评论
    document.querySelectorAll(".del-btn").forEach(btn=>{
        btn.onclick = function(){
            let idx = this.dataset.index;
            let replyIdx = this.dataset.reply;
            if(confirm("确定删除这条评论吗？")){
                if(replyIdx !== undefined){
                    commentData[idx].replies.splice(replyIdx,1);
                }else{
                    commentData.splice(idx,1);
                }
                saveArticleComments(currentArticle.id,commentData);
                renderComment();
            }
        }
    })

    //编辑评论
    document.querySelectorAll(".edit-btn").forEach(btn=>{
        btn.onclick = function(){
            let idx = this.dataset.index;
            let replyIdx = this.dataset.reply;
            let targetTextDom = this.closest(".comment-item,.reply-wrap").querySelector(".comment-text");
            let originText;
            if(replyIdx !== undefined){
                originText = commentData[idx].replies[replyIdx].content;
            }else{
                originText = commentData[idx].content;
            }
            targetTextDom.innerHTML = `
                <div class="edit-input-box">
                    <input class="edit-input" value="${escapeHtml(originText)}">
                    <button class="confirm-edit" data-index="${idx}" data-reply="${replyIdx??''}">确认修改</button>
                </div>
            `;
            targetTextDom.querySelector(".confirm-edit").onclick = function(){
                let newText = this.parentElement.querySelector(".edit-input").value.trim();
                if(!newText) return alert("内容不能为空");
                let i = this.dataset.index;
                let ri = this.dataset.reply;
                if(ri){
                    commentData[i].replies[ri].content = newText;
                }else{
                    commentData[i].content = newText;
                }
                saveArticleComments(currentArticle.id,commentData);
                renderComment();
            }
        }
    })
}

//发送主评论
sendMainCommentBtn.onclick = function(){
    let text = mainCommentInput.value.trim();
    if(!text) return;
    commentData.push({
        content:text,
        like:0,
        replies:[],
        isMine:true
    });
    mainCommentInput.value = "";
    saveArticleComments(currentArticle.id,commentData);
    renderComment();
}

//XSS过滤
function escapeHtml(str){
    return String(str).replace(/[&<>"']/g,m=>{
        const map = {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#039;'};
        return map[m];
    })
}

//==== 添加&编辑文章弹窗逻辑 ====
function openAddModal(){
    editMode = false;
    editingId = "";
    editorTitle.innerText = "撰写新文章";
    artTitleInput.value = "";
    artCategorySelect.value = "随笔";
    otherInputWrap.style.display = "none";
    artCustomCategory.value = "";
    artTagsInput.value = "";
    artContentInput.value = "";
    addModalMask.style.display = "flex";
    articleEditorOpen = true;
}
function closeAddModal(){
    addModalMask.style.display = "none";
    articleEditorOpen = false;
}
addArticleBtn.onclick = openAddModal;
//取消‑退出确认
cancelAddBtn.onclick = function(){
    if(confirm("确定退出编辑？退出后内容不会保存")){
        closeAddModal();
    }
}

saveNewArticleBtn.onclick = function(){
    const title = artTitleInput.value.trim();
    let category;
    if(artCategorySelect.value === "other"){
        category = artCustomCategory.value.trim();
        if(!category){alert("请输入自定义分类名称");return;}
    }else{
        category = artCategorySelect.value;
    }
    const tagStr = artTagsInput.value.trim();
    const content = artContentInput.value.trim();
    if(!title){alert("请填写文章标题");return;}
    if(!content){alert("请填写文章内容");return;}
    let tags = tagStr.split(",").map(t=>t.trim()).filter(t=>t);

    if(editMode){
        //编辑模式，覆盖旧数据
        const idx = articles.findIndex(x=>x.id===editingId);
        articles[idx].title = title;
        articles[idx].category = category;
        articles[idx].tags = tags;
        articles[idx].content = content;
    }else{
        //新增文章，强制初始化阅读、点赞为0
        const newArt = {
            id:genId(),
            title:title,
            category:category,
            tags:tags,
            content:content,
            readNum:0,
            likeNum:0
        };
        articles.push(newArt);
    }
    saveArticles();
    closeAddModal();
    renderFilterArticle();
}

//侧边内置导航点击
navItems.forEach(item=>{
    item.onclick = ()=>{
        document.querySelectorAll(".nav-item").forEach(nav=>nav.classList.remove("active"));
        item.classList.add("active");
        currentFilter = item.dataset.filter;
        renderFilterArticle();
    }
})

//搜索相关 localStorage
function getSearchHistory(){
    let data = localStorage.getItem("articleSearchHistory");
    return data ? JSON.parse(data) : [];
}
function saveSearchHistory(word){
    if(!word) return;
    let history = getSearchHistory();
    history = history.filter(item => item !== word);
    history.unshift(word);
    if(history.length > MAX_HISTORY) history.pop();
    localStorage.setItem("articleSearchHistory",JSON.stringify(history));
    renderHintBox();
}
function renderHintBox(){
    quickTagsBox.innerHTML = "";
    //收集全部标签
    const allTagsSet = new Set();
    articles.forEach(a=>a.tags.forEach(t=>allTagsSet.add(t)));
    const allTags = Array.from(allTagsSet);
    const showTags = allTags.slice(0,8);
    showTags.forEach(tag=>{
        let span = document.createElement("span");
        span.className = "quick-tag";
        span.innerText = tag;
        span.onclick = ()=>{inputDom.value=tag;doSearch();searchDropdown.style.display="none";}
        quickTagsBox.appendChild(span);
    })
    historyBox.innerHTML = "";
    const historyList = getSearchHistory();
    if(historyList.length===0){
        historyBox.innerHTML = `<span style="color:#999">暂无搜索记录</span>`;
        return;
    }
    historyList.forEach(word=>{
        let span = document.createElement("span");
        span.className = "history-word";
        span.innerText = word;
        span.onclick = ()=>{inputDom.value=word;doSearch();searchDropdown.style.display="none";}
        historyBox.appendChild(span);
    })
}

function renderFilterArticle(){
    let filtered;
    if(currentFilter === "all"){
        filtered = [...articles];
    }else{
        filtered = articles.filter(a=>a.category === currentFilter);
    }
    render(filtered);
}
function render(articleData){
    listDom.innerHTML = "";
    if(articleData.length===0){
        listDom.innerHTML = `<div class="empty-tip">没有找到匹配的文章</div>`;
        return;
    }
    articleData.forEach((art,index)=>{
        let tagHtml = "";
        art.tags.forEach(t=>tagHtml += `<span class="article-tag">${escapeHtml(t)}</span>`);
        const previewText = art.content.slice(0,120);
        //首页卡片隐藏阅读点赞
        listDom.innerHTML += `
        <div class="article-item">
            <h3 class="article-title" data-index="${index}">${escapeHtml(art.title)}</h3>
            <div style="font-size:13px;color:#666;margin-bottom:6px;">类别：${escapeHtml(art.category)}</div>
            <div>${tagHtml}</div>
            <div class="article-preview">${escapeHtml(previewText)}</div>
        </div>`;
    })
    document.querySelectorAll(".article-title").forEach(el=>{
        el.onclick = function(){
            const idx = this.dataset.index;
            openArticle(articleData[idx]);
        }
    })
}

function doSearch(){
    let keyword = inputDom.value.trim().toLowerCase();
    saveSearchHistory(inputDom.value.trim());
    if(!keyword){
        renderFilterArticle
        return;
    }
    let res = articles.filter(art=> art.tags.some(tag=>tag.toLowerCase().includes(keyword)));
    render(res);
}
btnDom.addEventListener("click",doSearch);
inputDom.addEventListener("keydown",e=>{if(e.key==="Enter") doSearch()})

//====个人主页====
function refreshHomePage(){
    //统计数据，全部使用安全数值
    let totalRead = 0;
    let totalLike = 0;
    articles.forEach(a=>{
        totalRead += safeNum(a.readNum);
        totalLike += safeNum(a.likeNum);
    });
    totalReadDom.innerText = totalRead;
    totalLikeDom.innerText = totalLike;
    workCountDom.innerText = articles.length;

    //渲染我的作品
    myWorkList.innerHTML = "";
    articles.forEach(art=>{
        const item = document.createElement("div");
        item.className = "mini-article-item";
        item.innerHTML = `
            <div class="mini-title">${escapeHtml(art.title)}</div>
            <div class="mini-info">阅读：${safeNum(art.readNum)}｜点赞：${safeNum(art.likeNum)}｜分类：${art.category}</div>
        `;
        item.onclick = ()=>openArticle(art);
        myWorkList.appendChild(item);
    })

    //渲染点赞过的文章
    likedArticleList.innerHTML = "";
    const likedArts = articles.filter(art=>likedArticleIds.includes(art.id));
    if(likedArts.length===0){
        likedArticleList.innerHTML = "<div style='padding:8px;color:#888;'>暂无点赞文章</div>";
        return;
    }
    likedArts.forEach(art=>{
        const item = document.createElement("div");
        item.className = "mini-article-item";
        item.innerHTML = `<div class="mini-title">${escapeHtml(art.title)}</div>`;
        item.onclick = ()=>openArticle(art);
        likedArticleList.appendChild(item);
    })
}
openHomeBtn.onclick = function(){
    refreshHomePage();
    homeMask.style.display = "block";
}
closeHomeBtn.onclick = function(){
    homeMask.style.display = "none";
}

//初始化
loadArticles();
loadLikedRecord();
renderHintBox();
document.querySelector('.nav-item[data-filter="all"]').classList.add("active");
renderFilterArticle();
</script>
</body>
</html>
