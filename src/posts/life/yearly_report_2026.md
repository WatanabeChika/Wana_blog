---
title: 我的 2026 年度总结
excerpt: 2026 年，依旧在成为人类的路上前进
date: 2026-12-31
isOriginal: true
category: 
    - Summary
---

::: tip 使用超过 1080px 宽度的 web 浏览器查看以获得最佳阅读体验。
:::

::: important
文章使用 [ECharts](https://echarts.apache.org) 构建可交互式图表。在切换色彩主题或改变屏幕尺寸后请**手动刷新**，使图表重新渲染以适应当前页面配置。
:::

时光荏苒，又是一年转瞬即逝。去年我曾说，为了对抗那种“一年好像什么都没发生”的虚无感，才决定自己动手写一份年度总结。没想到这个习惯居然真的坚持了下来，不仅如此，今年我还把记录的触角伸得更长了。

除了延续去年的“耳虫日记”和“动画时光”，今年我还引入了一个全新的维度——通过开源工具记录下我在电脑屏幕前的每一分每一秒。如果说去年的总结还只是管中窥豹，那么今年这份报告，大概已经算得上是一份相当详尽的“人类观察样本”了。

来看看 2026 年，在成为人类的路上，我都留下了些什么奇奇怪怪的数据和吐槽吧。

## 耳虫日记：大脑的背景音

今年，我依然忠实地记录着每天早上睁眼时大脑自动播放的“开机 BGM”。经过一整年的升级迭代，今年的记录不仅补全了歌手信息和封面，还支持了同一天出现多首耳虫的情况。

::: note
**随着今年听歌口味的微妙变化，我顺手微调了一下分类标准，仅供参考。**

- **VOCALOID**：通过电子歌声合成软件创作出的歌曲。
- **アニソン**：动画歌曲，包括动画的片头曲（OP）、片尾曲（ED）、插入曲（IN）、角色曲等。
- **LoveLive!**：由于在歌单中占比实在过于离谱，今年正式从动画歌曲中独立成类。!!这就是拉拉人的含金量吗!!
- **OST**：动画或影视作品的原声配乐（纯音乐为主）。
- **GAME MUSIC**：游戏音乐，包括游戏的主题曲、背景音乐、原声音乐等。
- **SPECIAL**：非以上几种类型的音乐，往往是某些画风突变的流行歌、儿歌、民乐或者神必曲目。
:::

::: echarts
```js
// 0. 获取数据
const rawData = await fetch(
    "/Wana_blog/assets/jsons/getup-music-2026.json",
).then((res) => res.json());

const isDarkMode = document.documentElement.getAttribute('data-theme') === 'dark';

const themeConfig = {
    textColor: isDarkMode ? '#e5e5e5' : '#334155',
    secondaryTextColor: isDarkMode ? '#94a3b8' : '#64748b',
    gapColor: isDarkMode ? '#18181b' : '#ffffff',
    emptyCellColor: isDarkMode ? '#27272a' : '#f1f5f9',
    splitLineColor: isDarkMode ? '#2e2e36' : '#e2e8f0',
    tooltipBg: isDarkMode ? 'rgba(24, 24, 27, 0.96)' : 'rgba(255, 255, 255, 0.96)',
    tooltipBorder: isDarkMode ? '#3f3f46' : '#cbd5e1',
    tooltipText: isDarkMode ? '#f4f4f5' : '#1e293b'
};

const typeMeta = {
    1: { label: 'VOCALOID', color: '#34d399' },
    2: { label: 'アニソン', color: '#38bdf8' },
    3: { label: 'LoveLive!', color: '#fb923c' },
    4: { label: 'OST', color: '#f472b6' },
    5: { label: 'GAME MUSIC', color: '#a78bfa' },
    6: { label: 'SPECIAL', color: '#64748b' },
};

const typeNameMap = Object.entries(typeMeta).reduce((acc, [id, meta]) => {
    acc[meta.label] = Number(id);
    return acc;
}, {});

const screenWidth = window.innerWidth;
const isSmallScreen = screenWidth < 768;
const height = isSmallScreen ? 790 : 515;

const escapeHtml = (val) => String(val ?? '').replace(/[&<>"']/g, (c) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
}[c]));

const isEmptyValue = (val) => {
    if (val == null) return true;
    return ['', '/', '无', '無'].includes(String(val).trim());
};

const normalizeCategory = (val) => {
    if (val == null) return '';
    const normalized = String(val).replace(/^20\d{2}-/, '').trim();
    return isEmptyValue(normalized) ? '' : normalized;
};

const normalizeText = (val) => (isEmptyValue(val) ? '' : String(val).trim());

const resolveTypeId = (val) => {
    const category = normalizeCategory(val);
    return typeNameMap[category] || 0;
};

const extractEntries = (record) => {
    if ('song' in record || 'type' in record) {
        return [{
            title: normalizeText(record.song),
            artist: normalizeText(record.artist),
            typeId: resolveTypeId(record.type),
        }];
    }

    const suffixes = [''];
    const maxSongs = Math.max(Number(record.songCount) || 1, 1);
    for (let i = 2; i <= maxSongs; i++) {
        suffixes.push(String(i));
    }

    const entries = suffixes.map((suffix) => ({
        title: normalizeText(record[`title${suffix}`]),
        artist: normalizeText(record[`artist${suffix}`]),
        typeId: resolveTypeId(record[`category${suffix}`]),
    })).filter((entry) => entry.title || entry.typeId);

    return entries.length ? entries : [{ title: '', artist: '', typeId: 0 }];
};

// 1. 日历与统计数据处理
const calendarData = [];
const songMap = {};
const pieStats = { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 };
const barStats = Array.from({ length: 12 }, () => ({ 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 }));

let activeDays = 0;
let totalSongs = 0;
const uniqueSongs = new Set();

rawData.forEach((record) => {
    const { date } = record;
    const entries = extractEntries(record);
    songMap[date] = entries;

    const validEntries = entries.filter((e) => e.typeId !== 0 || e.title);
    if (validEntries.length > 0) activeDays++;

    entries.forEach((entry, index) => {
        calendarData.push([date, entry.typeId, index, entries.length]);

        if (entry.typeId !== 0) {
            totalSongs++;
            if (entry.title) uniqueSongs.add(entry.title);
            pieStats[entry.typeId]++;

            const month = parseInt(date.split('-')[1], 10) - 1;
            if (month >= 0 && month <= 11) {
                barStats[month][entry.typeId]++;
            }
        }
    });
});

// 2. 曲风占比环形图数据（不硬编码 itemStyle.color，交由 visualMap 控制以支持点击筛选）
const pieData = Object.keys(pieStats).map((key) => {
    const typeId = Number(key);
    const meta = typeMeta[typeId];
    return {
        name: meta.label,
        value: [pieStats[typeId], typeId]
    };
}).filter((item) => item.value[0] > 0);

// 3. 月度曲风趋势柱状图数据（同样交由 visualMap 控制颜色与筛选）
const monthlyBarSeries = Object.keys(typeMeta).map((key) => {
    const typeId = Number(key);
    const meta = typeMeta[typeId];
    return {
        name: meta.label,
        type: 'bar',
        stack: 'monthTotal',
        xAxisIndex: 0,
        yAxisIndex: 0,
        barWidth: '55%',
        itemStyle: {
            borderRadius: 1.5
        },
        data: barStats.map((monthData, index) => [monthData[typeId], typeId, index]),
        encode: { x: 2, y: 0 }
    };
});

// 4. 日历自定义渲染（使用 api.style() 接收 visualMap 的颜色与显隐控制）
const renderCalendarItem = (params, api) => {
    const date = api.value(0);
    const typeId = api.value(1);
    const segmentIndex = api.value(2);
    const segmentCount = Math.max(api.value(3) || 1, 1);
    const cellPoint = api.coord(date);
    const cellWidth = params.coordSys.cellWidth;
    const cellHeight = params.coordSys.cellHeight;
    const inset = 0.6;

    const rawCellShape = {
        x: cellPoint[0] - cellWidth / 2 + inset,
        y: cellPoint[1] - cellHeight / 2 + inset,
        width: cellWidth - inset * 2,
        height: cellHeight - inset * 2
    };
    const clipArea = {
        x: params.coordSys.x,
        y: params.coordSys.y,
        width: params.coordSys.width,
        height: params.coordSys.height
    };
    const clippedX = Math.max(rawCellShape.x, clipArea.x);
    const clippedY = Math.max(rawCellShape.y, clipArea.y);
    const clippedRight = Math.min(rawCellShape.x + rawCellShape.width, clipArea.x + clipArea.width);
    const clippedBottom = Math.min(rawCellShape.y + rawCellShape.height, clipArea.y + clipArea.height);
    const cellShape = {
        x: clippedX,
        y: clippedY,
        width: clippedRight - clippedX,
        height: clippedBottom - clippedY
    };

    if (cellShape.width <= 0 || cellShape.height <= 0 || typeId === 0) {
        return null;
    }

    const { x, y, width, height } = cellShape;
    const cornerRadius = Math.min(3.5, width / 2, height / 2);
    const right = x + width;
    const bottom = y + height;
    const centerX = x + width / 2;
    const centerY = y + height / 2;
    const segmentStyle = api.style({
        stroke: themeConfig.gapColor,
        lineWidth: 1.2
    });

    let segmentShape;
    if (segmentCount === 1) {
        segmentShape = {
            type: 'rect',
            shape: { x, y, width, height, r: cornerRadius },
            style: segmentStyle
        };
    } else if (segmentCount === 2) {
        segmentShape = {
            type: 'polygon',
            shape: {
                points: segmentIndex === 0
                    ? [[x, y], [right, y], [x, bottom]]
                    : [[right, bottom], [x, bottom], [right, y]]
            },
            style: segmentStyle
        };
    } else {
        segmentShape = {
            type: 'sector',
            shape: {
                cx: centerX,
                cy: centerY,
                r0: 0,
                r: Math.max(width, height),
                startAngle: -Math.PI / 2 + (Math.PI * 2 * segmentIndex) / segmentCount,
                endAngle: -Math.PI / 2 + (Math.PI * 2 * (segmentIndex + 1)) / segmentCount,
                clockwise: true
            },
            style: segmentStyle
        };
    }

    const children = [segmentShape];
    if (segmentIndex === 0) {
        children.push({
            type: 'rect',
            shape: { x, y, width, height, r: cornerRadius },
            style: {
                fill: 'transparent',
                stroke: themeConfig.gapColor,
                lineWidth: 1.2
            },
            silent: true
        });
    }

    return {
        type: 'group',
        clipPath: {
            type: 'rect',
            shape: { x, y, width, height, r: cornerRadius }
        },
        children
    };
};

const year = rawData[0]?.date?.slice(0, 4) || '2026';

const option = {
    backgroundColor: 'transparent',
    title: [
        {
            text: `${year} 年度起床音乐概览：记录 ${activeDays} 天 · 累计播放 ${totalSongs} 首`,
            left: 'center',
            top: 4,
            textStyle: { color: themeConfig.textColor, fontSize: isSmallScreen ? 11.5 : 13.5, fontWeight: 'bold' }
        },
        {
            text: '曲风分布占比',
            left: isSmallScreen ? '50%' : '24%',
            top: isSmallScreen ? 186 : 184,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        {
            text: '月度曲风趋势',
            left: isSmallScreen ? '50%' : '74%',
            top: isSmallScreen ? 472 : 184,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        }
    ],
    // 分类图例置于底部，支持多选联动，并在屏幕宽度 < 1080 时自动隐藏文字防超框
    visualMap: {
        type: 'piecewise',
        orient: 'horizontal',
        left: 'center',
        top: isSmallScreen ? 748 : 472,
        itemWidth: 20,
        itemHeight: 12,
        textGap: 6,
        showLabel: window.innerWidth >= 1080,
        itemGap: isSmallScreen ? 10 : 18,
        dimension: 1,
        selectedMode: 'multiple',
        seriesIndex: [0, 1, 2, 3, 4, 5, 6, 7],
        textStyle: {
            color: themeConfig.secondaryTextColor,
            fontSize: 12,
            fontWeight: 'bold',
            overflow: 'truncate'
        },
        pieces: Object.entries(typeMeta).map(([id, meta]) => ({
            value: Number(id),
            label: meta.label,
            color: meta.color
        }))
    },
    tooltip: {
        trigger: 'item',
        enterable: true,
        confine: true,
        backgroundColor: themeConfig.tooltipBg,
        borderColor: themeConfig.tooltipBorder,
        textStyle: { color: themeConfig.tooltipText, fontSize: 12.5 },
        extraCssText: 'user-select:text; pointer-events:auto;',
        formatter: (params) => {
            if (params.seriesIndex === 0) {
                const date = params.value[0];
                const entries = (songMap[date] || []).filter((e) => e.typeId !== 0 || e.title);
                if (!entries.length) {
                    return null;
                }
                const itemsHtml = entries.map((entry, idx) => {
                    const meta = typeMeta[entry.typeId] || { label: '未知', color: '#64748b' };
                    const blockStyle = idx > 0
                        ? `margin-top:6px;padding-top:6px;border-top:1px dashed ${themeConfig.splitLineColor};`
                        : '';
                    const artistLine = entry.artist
                        ? `<div style="max-width:260px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">演唱歌手: <b title="${escapeHtml(entry.artist)}">${escapeHtml(entry.artist)}</b></div>`
                        : '';
                    return `
                    <div style="${blockStyle}">
                        <div><span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:${meta.color};margin-right:5px;"></span>曲风分类: <b>${escapeHtml(meta.label)}</b></div>
                        <div style="white-space:nowrap;">起床曲目: <b>${escapeHtml(entry.title || meta.label)}</b></div>
                        ${artistLine}
                    </div>`;
                }).join('');

                const countHeader = entries.length > 1 ? ` · 共 <b>${entries.length} 首</b>` : '';
                return `
                <div style="line-height:1.65;">
                    <b>${escapeHtml(date)}</b>${countHeader}
                    ${itemsHtml}
                </div>`;
            }

            const count = Array.isArray(params.value) ? params.value[0] : params.value;
            if (params.seriesName === '曲风占比') {
                return `<b>${escapeHtml(params.name)}</b><br/>全年累计: <b>${count} 首</b> (${params.percent}%)`;
            }
            return `<b>${escapeHtml(params.name)}</b><br/>${escapeHtml(params.seriesName)}: <b>${count} 首</b>`;
        }
    },
    calendar: {
        range: String(year),
        top: 52,
        left: isSmallScreen ? 22 : 38,
        right: isSmallScreen ? 10 : 14,
        height: 106,
        cellSize: 'auto',
        splitLine: { show: false },
        itemStyle: {
            color: themeConfig.emptyCellColor,
            borderColor: themeConfig.gapColor,
            borderWidth: 1.2
        },
        yearLabel: { show: false },
        dayLabel: { firstDay: 1, nameMap: 'ZH', color: themeConfig.secondaryTextColor, fontSize: 10 },
        monthLabel: { nameMap: 'cn', color: themeConfig.secondaryTextColor, fontSize: 10, margin: 8 }
    },
    grid: {
        left: isSmallScreen ? 38 : '53%',
        right: 20,
        top: isSmallScreen ? 506 : 220,
        height: isSmallScreen ? 205 : 210
    },
    xAxis: {
        type: 'category',
        data: ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'],
        axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10, interval: 0 },
        axisTick: { show: false },
        axisLine: { show: false }
    },
    yAxis: {
        type: 'value',
        splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
        axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
    },
    series: [
        {
            type: 'custom',
            coordinateSystem: 'calendar',
            renderItem: renderCalendarItem,
            data: calendarData,
            z: 2
        },
        {
            name: '曲风占比',
            type: 'pie',
            center: isSmallScreen ? ['50%', 334] : ['24%', 336],
            radius: isSmallScreen ? ['15%', '27%'] : ['18%', '32%'],
            avoidLabelOverlap: true,
            bleedMargin: 20,
            itemStyle: {
                borderRadius: 5,
                borderColor: themeConfig.gapColor,
                borderWidth: 2
            },
            label: {
                show: true,
                formatter: '{b}\n{d}%',
                fontSize: 10.5,
                lineHeight: 14,
                color: themeConfig.textColor
            },
            labelLayout: { hideOverlap: true },
            labelLine: { length: 9, length2: 11, smooth: true },
            encode: { value: 0 },
            data: pieData
        },
        ...monthlyBarSeries
    ]
};
```
:::

相比去年的 315 天，今年我大脑音响的“开机率”再创新高：全年共有 **333 天** 在起床时响起了旋律，占比高达 **91.2%**，其中甚至有 5 天出现了“双曲联播”的盛况，累计播放 338 首。尤其是 11 月，更是达成了整月无休的“全勤”成就。

从曲风趋势来看，2026 年呈现出非常明显的“上下半场”格局：上半年是 LoveLive! 的绝对主场，从 μ's、Aqours 到虹咲、Liella! 再到莲之空，几乎承包了前几个月的早晨；而到了下半年，随着补番节奏的加快，アニソン 与 OST 全面接管了我的听觉皮层。单曲排行方面，今年雨露均沾了不少，《どきどきアイデアをよろしく!》和《Flying Skyhigh》以 4 次并列年度冠军。

当然，最让我乐不可支的还是那些画风清奇的 SPECIAL 时刻：比如 4 月 15 日醒来脑子里突然唱起了索朗扎西的《姑娘我爱你》，8 月 18 日是《奇思妙想喜羊羊》，11 月 10 日更是直接响起了天气预报御用 BGM《渔舟唱晚》……!!大脑你到底在后台随机播放些什么啊!!

今年我还顺手给耳虫日记做了一张封面拼图日历，看着 365 个小格子被五颜六色的专辑封面填满，确实比纯文字有实感得多。

::: details 年度耳虫封面日历（长图）
![](/assets/images/yearly-report-2026/earworm-calendar.jpg)
:::

## 动画时光：异世界的二十五天

::: note
以下分析是通过从 [Bangumi](https://bgm.tv/) 上获取的源数据经整理统计而成。

关于**时长计算**：总时长是通过获取条目里每一个分集的时长标签，再进行加和得到的。由于分析时以条目为单位，故不包含已经看了一部分但仍未看完的条目集数时长。
:::

延续去年的传统，今年我照例对自己那名为“二次元”的切面进行了一番并不严谨的考古。

经严密计算，2026 年我在动画的世界里整整耗去了 **25 天 7 小时 17 分钟 7 秒**。如果说去年 21 天的“异世界时长”已经让我觉得有些离谱，那今年更是直接把这一数字推到了全年时间的 6.9%——四舍五入，几乎有将近一个月的时间是在屏幕那头别人的故事里度过的。

在数量上，今年一共看完了 **178** 部作品（含 TV、剧场版、Web、OVA 等），比起去年的 96 部几乎翻了个倍!!当然，这里面混了不少像《网球并不可笑嘛》这样的泡面番和各路短篇 OVA 凑数!!。

不过，整份数据里最让我开心的一栏并不是总时长，而是“社交含金量”的暴涨：在这 178 部作品里，足足有 **26** 部是和朋友们一同观看的，比去年的 10 部翻了不止一倍。靠着 Syncplay 同步进度条，很多原本可能一个人默默刷完的番剧，都多了一份隔着屏幕同步吐槽的快乐——比起单纯堆叠阅片量，这些“共同在场”的夜晚，大概才是 2026 年最值得珍藏的切片。

::: echarts
```js
// 0. 获取数据
const rawData = await fetch(
    "/Wana_blog/assets/jsons/bgm-collection-data-2026.json",
).then((res) => res.json());

const isDarkMode = document.documentElement.getAttribute('data-theme') === 'dark';

const themeConfig = {
    textColor: isDarkMode ? '#e5e5e5' : '#334155',
    secondaryTextColor: isDarkMode ? '#94a3b8' : '#64748b',
    starColor: isDarkMode ? '#facc15' : '#d97706',
    gapColor: isDarkMode ? '#18181b' : '#ffffff',
    emptyCellColor: isDarkMode ? '#27272a' : '#f1f5f9',
    splitLineColor: isDarkMode ? '#2e2e36' : '#e2e8f0',
    tooltipBg: isDarkMode ? 'rgba(24, 24, 27, 0.96)' : 'rgba(255, 255, 255, 0.96)',
    tooltipBorder: isDarkMode ? '#3f3f46' : '#cbd5e1',
    tooltipText: isDarkMode ? '#f4f4f5' : '#1e293b'
};

const categoryMeta = {
    'TV': { color: '#38bdf8', hover: '#7dd3fc' },
    'OVA': { color: '#34d399', hover: '#6ee7b7' },
    '剧场版': { color: '#fb923c', hover: '#fdba74' },
    'WEB': { color: '#f472b6', hover: '#f9a8d4' },
    '动态漫画': { color: '#a78bfa', hover: '#c4b5fd' },
    '其他': { color: '#64748b', hover: '#94a3b8' }
};

const sourceMeta = {
    '漫画改': '#a78bfa',
    '原创': '#38bdf8',
    '小说改': '#34d399',
    '游戏改': '#fb923c',
    '影视改': '#f472b6'
};

const screenWidth = window.innerWidth;
const isSmallScreen = screenWidth < 768;
const height = isSmallScreen ? 1780 : 960;

const escapeHtml = (val) => String(val ?? '').replace(/[&<>"']/g, (c) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
}[c]));

// 提取系列核心名称，避免同一系列的多季/多幕/OVA占满代表作列表
const getSeriesRoot = (title) => {
    if (!title) return '';
    let s = String(title).trim();
    s = s.replace(/^(剧场版|电影|NOMAD)\s+/i, '');
    if (s.startsWith('侵略') && s.includes('乌贼娘')) return '侵略!乌贼娘';
    if (s.startsWith('女子落')) return '女子落语';
    if (s.startsWith('棋魂')) return '棋魂';
    if (s.startsWith('未来日记')) return '未来日记';
    if (s.startsWith('悠久之翼')) return '悠久之翼';
    if (s.startsWith('银河天使')) return '银河天使';
    s = s.split(/[×～~]/)[0];
    s = s.replace(/\s+(第[一二三四五六七八九十\d]+[季期幕章话]|最终[季章]|[2-9]期|Part\.?\d+|OVA|OAD|SP|特别篇|剧场版|The\s+\w+|LOST\s+GIRLS|Q版剧场|无悔的选择|红莲之绊篇|柯里乌斯之梦|lovelove大作战.*|这次是真正的.*|通往.*|胜利之箭.*|501部队.*|沙英.*|暗黑王子|荆姬|排气|燃烧|压缩|恋爱故事.*|我的心是.*).*$/i, '');
    s = s.replace(/[23ⅡⅢZ]$/, '');
    return s.trim();
};

// 1. 数据清洗与多维聚合
const animeList = Array.isArray(rawData) ? rawData : (rawData.data || []);
const targetYear = rawData?.meta?.target_year || 2026;

const animeFilterDict = {
    category: ['TV', 'WEB', 'OVA', '剧场版', '动态漫画', '其他'],
    source: ['原创', '漫画改', '游戏改', '小说改', '影视改'],
    type: [
        '科幻', '喜剧', '同人', '百合', '校园', '惊悚', '后宫',
        '机战', '悬疑', '恋爱', '奇幻', '推理', '运动', '耽美', '音乐',
        '战斗', '冒险', '萌系', '穿越', '玄幻', '乙女', '恐怖', '历史',
        '日常', '剧情', '武侠', '美食', '职场'
    ]
};

const createBucket = () => ({
    count: 0,
    seconds: 0,
    ratedCount: 0,
    rateSum: 0,
    goodCount: 0,
    seriesMap: new Map()
});

const stats = {
    category: {},
    source: {},
    type: {},
    studio: {},
    director: {},
    actor: {}
};

const monthlyStats = Array.from({ length: 12 }, () => ({
    total: 0,
    seconds: 0,
    ratedCount: 0,
    rateSum: 0,
    byCat: { 'TV': 0, 'OVA': 0, '剧场版': 0, 'WEB': 0, '其他': 0 },
    seriesMap: new Map()
}));

const addWorkToMap = (map, item) => {
    const root = getSeriesRoot(item.title);
    if (!root) return;
    const prev = map.get(root);
    const rate = Number(item.rate) || 0;
    const dur = Number(item.duration) || 0;
    if (!prev || rate > prev.rate || (rate === prev.rate && dur > prev.dur)) {
        map.set(root, { rate, dur });
    }
};

const getTopWorks = (seriesMap, limit = 4) => {
    return [...seriesMap.entries()]
        .sort((a, b) => b[1].rate - a[1].rate || b[1].dur - a[1].dur)
        .slice(0, limit)
        .map(([name]) => `《${name}》`);
};

const recordEntity = (map, key, item) => {
    if (!key) return;
    if (!map[key]) map[key] = createBucket();
    const b = map[key];
    b.count++;
    b.seconds += Number(item.duration) || 0;
    if (item.rate > 0) {
        b.ratedCount++;
        b.rateSum += item.rate;
        if (item.rate >= 7) b.goodCount++;
    }
    addWorkToMap(b.seriesMap, item);
};

let totalSeconds = 0;
let totalRatedCount = 0;
let totalRateSum = 0;
let minReleaseYear = 9999;
let maxReleaseYear = 0;

animeList.forEach((item) => {
    const dur = Number(item.duration) || 0;
    totalSeconds += dur;
    if (item.rate > 0) {
        totalRatedCount++;
        totalRateSum += item.rate;
    }
    if (item.date) {
        const y = parseInt(item.date.slice(0, 4), 10);
        if (y > 1900 && y < minReleaseYear) minReleaseYear = y;
        if (y > 1900 && y > maxReleaseYear) maxReleaseYear = y;
    }

    const uniqueTags = [...new Set(item.tags || [])];
    let primaryCat = '其他';

    uniqueTags.forEach((tag) => {
        if (animeFilterDict.category.includes(tag)) {
            recordEntity(stats.category, tag, item);
            if (primaryCat === '其他' && ['TV', 'OVA', '剧场版', 'WEB'].includes(tag)) {
                primaryCat = tag;
            }
        } else if (animeFilterDict.source.includes(tag)) {
            recordEntity(stats.source, tag, item);
        } else if (animeFilterDict.type.includes(tag)) {
            recordEntity(stats.type, tag, item);
        }
    });

    if (item.updated_at) {
        const monthIdx = parseInt(item.updated_at.slice(5, 7), 10) - 1;
        if (monthIdx >= 0 && monthIdx < 12) {
            const m = monthlyStats[monthIdx];
            m.total++;
            m.seconds += dur;
            m.byCat[primaryCat] = (m.byCat[primaryCat] || 0) + 1;
            if (item.rate > 0) {
                m.ratedCount++;
                m.rateSum += item.rate;
            }
            addWorkToMap(m.seriesMap, item);
        }
    }

    [...new Set(item.studios || [])].forEach((s) => recordEntity(stats.studio, s, item));
    [...new Set(item.directors || [])].forEach((d) => recordEntity(stats.director, d, item));
    [...new Set(item.actors || [])].forEach((a) => recordEntity(stats.actor, a, item));
});

const toSortedList = (map, limit = 0) => {
    let arr = Object.entries(map).map(([name, b]) => ({
        name,
        value: b.count,
        hours: +(b.seconds / 3600).toFixed(1),
        avgRate: b.ratedCount ? +(b.rateSum / b.ratedCount).toFixed(1) : 0,
        goodCount: b.goodCount,
        works: getTopWorks(b.seriesMap, 4)
    })).filter((i) => i.value > 0);
    arr.sort((a, b) => b.value - a.value || b.hours - a.hours);
    return limit > 0 ? arr.slice(0, limit) : arr;
};

const categoryData = toSortedList(stats.category);
const sourceData = toSortedList(stats.source);
const typeTop8 = toSortedList(stats.type, 8);
const studioTop8 = toSortedList(stats.studio, 8).reverse();
const directorTop8 = toSortedList(stats.director, 8).reverse();
const actorTop8 = toSortedList(stats.actor, 8).reverse();

const totalHours = (totalSeconds / 3600).toFixed(1);
const overallAvgRate = totalRatedCount ? (totalRateSum / totalRatedCount).toFixed(2) : '0.0';

// 2. 构建子图表系列生成函数
// (A) 月度趋势系列：将折线面积层分离为 silent 底层，保证柱状图悬停高亮灵敏且整列可触发 Tooltip
const catKeys = ['TV', 'OVA', '剧场版', 'WEB'];
const monthlyHoursData = monthlyStats.map((m) => +(m.seconds / 3600).toFixed(1));

const monthlyAreaBgSeries = {
    name: '观看时长背景',
    type: 'line',
    xAxisIndex: 0,
    yAxisIndex: 1,
    smooth: 0.35,
    symbol: 'none',
    silent: true,
    z: 1,
    lineStyle: { width: 0 },
    areaStyle: {
        color: {
            type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
            colorStops: [
                { offset: 0, color: 'rgba(250, 204, 21, 0.22)' },
                { offset: 1, color: 'rgba(250, 204, 21, 0.0)' }
            ]
        }
    },
    tooltip: { show: false },
    data: monthlyHoursData
};

const monthlyBarSeries = catKeys.map((cat) => ({
    name: cat,
    type: 'bar',
    stack: 'monthAnime',
    xAxisIndex: 0,
    yAxisIndex: 0,
    barWidth: '54%',
    z: 3,
    itemStyle: {
        color: categoryMeta[cat].color,
        borderColor: themeConfig.gapColor,
        borderWidth: 1,
        borderRadius: 2
    },
    emphasis: {
        itemStyle: {
            color: categoryMeta[cat].hover
        }
    },
    data: monthlyStats.map((m) => m.byCat[cat] || 0)
}));

const monthlyLineSeries = {
    name: '观看时长',
    type: 'line',
    xAxisIndex: 0,
    yAxisIndex: 1,
    smooth: 0.35,
    symbol: 'circle',
    symbolSize: 6,
    z: 4,
    itemStyle: { color: '#facc15' },
    lineStyle: { width: 2.2, color: '#facc15' },
    emphasis: {
        scale: 1.4,
        itemStyle: { borderColor: '#ffffff', borderWidth: 1.5 }
    },
    data: monthlyHoursData
};

// (B) 雷达图非线性缩放（平方根映射，避免极值压缩小分类）
const maxGenreSqrt = Math.sqrt(Math.max(...typeTop8.map((i) => i.value), 10) * 1.15);
const radarIndicators = typeTop8.map((i) => ({
    name: `${i.name} (${i.value})`,
    max: +maxGenreSqrt.toFixed(2)
}));

// (C) 制作公司 / 监督 / 声优 统一三维棒棒糖胶囊图构造器（流光渐变导轨）
const createRankingSeries = (roleLabel, data, xAxisIdx, yAxisIdx, mainColor, startColor, endColor) => [
    {
        name: roleLabel,
        type: 'bar',
        xAxisIndex: xAxisIdx,
        yAxisIndex: yAxisIdx,
        barWidth: 5,
        itemStyle: {
            color: {
                type: 'linear', x: 0, y: 0, x2: 1, y2: 0,
                colorStops: [
                    { offset: 0, color: startColor },
                    { offset: 1, color: endColor }
                ]
            },
            borderRadius: [3, 0, 0, 3]
        },
        data: data.map((i) => ({ value: i.value, raw: i, roleLabel }))
    },
    {
        name: roleLabel,
        type: 'scatter',
        xAxisIndex: xAxisIdx,
        yAxisIndex: yAxisIdx,
        symbolSize: (val, params) => {
            const hours = params.data?.raw?.hours || 4;
            return Math.max(10.5, Math.min(20, 7.5 + Math.sqrt(hours) * 1.65));
        },
        itemStyle: {
            color: mainColor,
            borderColor: themeConfig.gapColor,
            borderWidth: 1.5,
            shadowBlur: 6,
            shadowColor: endColor
        },
        emphasis: {
            scale: 1.22,
            itemStyle: { borderColor: '#ffffff', borderWidth: 1.5 }
        },
        label: {
            show: true,
            position: 'right',
            distance: 6,
            formatter: (p) => {
                const r = p.data.raw;
                const ratePart = r.avgRate ? ` · {star|★${r.avgRate}}` : '';
                return `{cnt|${r.value}部} {hr|· ${r.hours}h}${ratePart}`;
            },
            rich: {
                cnt: { color: themeConfig.textColor, fontSize: 10, fontWeight: 'bold' },
                hr: { color: themeConfig.secondaryTextColor, fontSize: 9.5 },
                star: { color: themeConfig.starColor, fontSize: 10, fontWeight: 'bold' }
            }
        },
        data: data.map((i) => ({ value: i.value, raw: i, roleLabel }))
    }
];

// (D) 统一富文本 Tooltip 渲染器
const renderEntityTooltip = (titleLabel, raw) => {
    const cleanName = String(raw.name).replace(/\u200B/g, '');
    const rateText = raw.avgRate ? `<b>★ ${raw.avgRate} 分</b>` : '暂无评分';
    const worksText = raw.works?.length ? escapeHtml(raw.works.join(' ')) : '无';
    return `
    <div style="line-height:1.65;max-width:290px;white-space:normal;word-break:break-word;">
        <b>${escapeHtml(cleanName)}</b> <span style="color:${themeConfig.secondaryTextColor};font-size:11px;">[${escapeHtml(titleLabel)}]</span><br/>
        观看数量: <b>${raw.value} 部</b> · 累计时长: <b>${raw.hours} h</b><br/>
        平均评分: ${rateText}<br/>
        代表系列: <b>${worksText}</b>
    </div>`;
};

const renderMonthlyTooltip = (mIdx, monthName) => {
    const m = monthlyStats[mIdx];
    if (!m) return null;
    const hours = (m.seconds / 3600).toFixed(1);
    const avg = m.ratedCount ? `★ ${(m.rateSum / m.ratedCount).toFixed(1)} 分` : '暂无评分';
    const worksList = getTopWorks(m.seriesMap, 4);
    const worksText = worksList.length ? escapeHtml(worksList.join(' ')) : '无';
    return `
    <div style="line-height:1.65;max-width:290px;white-space:normal;word-break:break-word;">
        <b>${escapeHtml(monthName)}</b> · 共观看 <b>${m.total} 部</b><br/>
        累计时长: <b>${hours} 小时</b> · 均分: <b>${avg}</b><br/>
        载体分布: TV <b>${m.byCat['TV']}</b> / OVA <b>${m.byCat['OVA']}</b> / 剧场版 <b>${m.byCat['剧场版']}</b> / WEB <b>${m.byCat['WEB']}</b><br/>
        当月代表作: <b>${worksText}</b>
    </div>`;
};

const option = {
    backgroundColor: 'transparent',
    title: [
        {
            text: `${targetYear} 年度番剧阅片概览：累计观看 ${animeList.length} 部 · 总时长 ${totalHours} 小时`,
            left: 'center',
            top: 4,
            textStyle: { color: themeConfig.textColor, fontSize: isSmallScreen ? 11 : 13.5, fontWeight: 'bold' }
        },
        // 左栏三图：放送载体与改编来源 / 热门题材偏好与佳作雷达 / 月度阅片量与时长趋势
        {
            text: '放送载体与改编来源',
            left: isSmallScreen ? '50%' : '24%',
            top: isSmallScreen ? 42 : 42,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        {
            text: '热门题材偏好与佳作雷达',
            left: isSmallScreen ? '50%' : '24%',
            top: isSmallScreen ? 310 : 340,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        {
            text: '月度阅片量与时长趋势',
            left: isSmallScreen ? '50%' : '24%',
            top: isSmallScreen ? 605 : 648,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        // 右栏三图（同列垂直对齐）：制作公司 / 动画监督 / 主役声优
        {
            text: '常看动画制作公司 Top 8',
            left: isSmallScreen ? '50%' : '75%',
            top: isSmallScreen ? 895 : 42,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        {
            text: '常看动画监督 Top 8',
            left: isSmallScreen ? '50%' : '75%',
            top: isSmallScreen ? 1185 : 340,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        },
        {
            text: '常看主役声优 Top 8',
            left: isSmallScreen ? '50%' : '75%',
            top: isSmallScreen ? 1475 : 648,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: 13, fontWeight: 'bold' }
        }
    ],
    legend: [
        {
            data: ['观看总计 (部)', '佳作数量 (≥7分)'],
            left: isSmallScreen ? 'center' : '13%',
            top: isSmallScreen ? 562 : 604,
            itemWidth: 11,
            itemHeight: 7,
            itemGap: 14,
            textStyle: { color: themeConfig.secondaryTextColor, fontSize: 11 }
        },
        {
            data: ['TV', 'OVA', '剧场版', 'WEB', '观看时长'],
            left: isSmallScreen ? 'center' : '7%',
            top: isSmallScreen ? 850 : 904,
            itemWidth: 11,
            itemHeight: 7,
            itemGap: 10,
            textStyle: { color: themeConfig.secondaryTextColor, fontSize: 11 }
        }
    ],
    tooltip: {
        trigger: 'item',
        confine: true,
        backgroundColor: themeConfig.tooltipBg,
        borderColor: themeConfig.tooltipBorder,
        textStyle: { color: themeConfig.tooltipText, fontSize: 12.5 },
        formatter: (params) => {
            if (Array.isArray(params)) {
                const first = params[0];
                if (!first) return null;
                return renderMonthlyTooltip(first.dataIndex, first.name);
            }
            if (params.seriesName === '放送载体' || params.seriesName === '改编来源') {
                return renderEntityTooltip(params.seriesName, params.data.raw);
            }
            if (['TV', 'OVA', '剧场版', 'WEB', '观看时长'].includes(params.seriesName)) {
                return renderMonthlyTooltip(params.dataIndex, params.name);
            }
            if (params.seriesType === 'radar') {
                const lines = typeTop8.map((t) => (
                    `<span style="display:inline-block;width:44px;"><b>${escapeHtml(t.name)}</b></span> <b>${t.value}</b>部 (≥7分 <b>${t.goodCount}</b>部 · ${t.hours}h · ★${t.avgRate || '-'})`
                )).join('<br/>');
                return `<div style="line-height:1.65;"><b>热门题材偏好与佳作详情</b><br/>${lines}</div>`;
            }
            if (params.data?.raw && params.data?.roleLabel) {
                return renderEntityTooltip(params.data.roleLabel, params.data.raw);
            }
            return null;
        }
    },
    radar: {
        center: isSmallScreen ? ['50%', 450] : ['24%', 484],
        radius: isSmallScreen ? 86 : 92,
        splitNumber: 4,
        axisName: {
            color: themeConfig.textColor,
            fontSize: 11,
            fontWeight: 'bold'
        },
        axisNameGap: 8,
        splitArea: {
            areaStyle: {
                color: isDarkMode
                    ? ['rgba(39, 39, 42, 0.45)', 'rgba(24, 24, 27, 0.45)']
                    : ['rgba(241, 245, 249, 0.7)', 'rgba(255, 255, 255, 0.7)']
            }
        },
        axisLine: { lineStyle: { color: themeConfig.splitLineColor } },
        splitLine: { lineStyle: { color: themeConfig.splitLineColor } },
        indicator: radarIndicators
    },
    grid: [
        // Grid 0: 月度阅片量与时长双轴图（配置独立 axis 触发器，鼠标在整列任意位置均可触发详情）
        {
            left: isSmallScreen ? 36 : 36,
            right: isSmallScreen ? 42 : '55%',
            top: isSmallScreen ? 642 : 688,
            height: isSmallScreen ? 185 : 190,
            tooltip: {
                trigger: 'axis',
                axisPointer: {
                    type: 'shadow',
                    shadowStyle: {
                        color: isDarkMode ? 'rgba(255, 255, 255, 0.05)' : 'rgba(15, 23, 42, 0.04)'
                    }
                }
            }
        },
        // Grid 1: 常看动画制作公司 Top 8（右栏第 1 行）
        {
            left: isSmallScreen ? 95 : '59%',
            right: isSmallScreen ? 20 : 24,
            top: isSmallScreen ? 930 : 76,
            height: isSmallScreen ? 225 : 222
        },
        // Grid 2: 常看动画监督 Top 8（右栏第 2 行）
        {
            left: isSmallScreen ? 95 : '59%',
            right: isSmallScreen ? 20 : 24,
            top: isSmallScreen ? 1220 : 374,
            height: isSmallScreen ? 225 : 222
        },
        // Grid 3: 常看主役声优 Top 8（右栏第 3 行）
        {
            left: isSmallScreen ? 95 : '59%',
            right: isSmallScreen ? 20 : 24,
            top: isSmallScreen ? 1510 : 682,
            height: isSmallScreen ? 225 : 222
        }
    ],
    xAxis: [
        {
            type: 'category',
            gridIndex: 0,
            data: ['1月', '2月', '3月', '4月', '5月', '6月', '7月', '8月', '9月', '10月', '11月', '12月'],
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10, interval: 0 },
            axisTick: { show: false },
            axisLine: { show: false }
        },
        {
            type: 'value',
            gridIndex: 1,
            splitNumber: 4,
            max: (val) => Math.ceil(val.max * 1.68),
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        },
        {
            type: 'value',
            gridIndex: 2,
            splitNumber: 4,
            max: (val) => Math.ceil(val.max * 1.68),
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        },
        {
            type: 'value',
            gridIndex: 3,
            splitNumber: 4,
            max: (val) => Math.ceil(val.max * 1.68),
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        }
    ],
    yAxis: [
        {
            type: 'value',
            gridIndex: 0,
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        },
        {
            type: 'value',
            gridIndex: 0,
            position: 'right',
            splitLine: { show: false },
            axisLabel: { color: '#facc15', fontSize: 10, formatter: '{value}h' }
        },
        {
            type: 'category',
            gridIndex: 1,
            data: studioTop8.map((i) => i.name),
            axisTick: { show: false },
            axisLine: { show: false },
            axisLabel: {
                color: themeConfig.textColor,
                fontSize: 10.5,
                fontWeight: 'bold',
                width: 82,
                overflow: 'truncate'
            }
        },
        {
            type: 'category',
            gridIndex: 2,
            data: directorTop8.map((i) => i.name),
            axisTick: { show: false },
            axisLine: { show: false },
            axisLabel: {
                color: themeConfig.textColor,
                fontSize: 11,
                fontWeight: 'bold',
                width: 82,
                overflow: 'truncate'
            }
        },
        {
            type: 'category',
            gridIndex: 3,
            data: actorTop8.map((i) => i.name),
            axisTick: { show: false },
            axisLine: { show: false },
            axisLabel: {
                color: themeConfig.textColor,
                fontSize: 11,
                fontWeight: 'bold',
                width: 82,
                overflow: 'truncate'
            }
        }
    ],
    series: [
        // 1. 内实心饼图：放送载体（添加零宽字符 \u200B 避免与月度柱状图图例联动）
        {
            name: '放送载体',
            type: 'pie',
            center: isSmallScreen ? ['50%', 176] : ['24%', 180],
            radius: [0, 48],
            minAngle: 22,
            itemStyle: {
                borderRadius: 3,
                borderColor: themeConfig.gapColor,
                borderWidth: 1.5
            },
            label: {
                show: true,
                position: 'inner',
                fontSize: 9.5,
                fontWeight: 'bold',
                lineHeight: 11,
                color: '#ffffff',
                formatter: (p) => {
                    const clean = String(p.name).replace(/\u200B/g, '');
                    return p.percent >= 18 ? `${clean}\n${Math.round(p.percent)}%` : clean;
                }
            },
            labelLine: { show: false },
            data: categoryData.map((i) => ({
                name: `${i.name}\u200B`,
                value: i.value,
                raw: i,
                itemStyle: { color: categoryMeta[i.name]?.color || '#64748b' }
            }))
        },
        // 2. 外圆环：改编来源
        {
            name: '改编来源',
            type: 'pie',
            center: isSmallScreen ? ['50%', 176] : ['24%', 180],
            radius: [60, 86],
            minAngle: 12,
            avoidLabelOverlap: true,
            itemStyle: {
                borderRadius: 5,
                borderColor: themeConfig.gapColor,
                borderWidth: 2
            },
            label: {
                show: true,
                formatter: '{b}\n{d}%',
                fontSize: 10.5,
                lineHeight: 13.5,
                color: themeConfig.textColor
            },
            labelLayout: { hideOverlap: true },
            labelLine: { length: 8, length2: 10, smooth: true },
            data: sourceData.map((i) => ({
                name: i.name,
                value: i.value,
                raw: i,
                itemStyle: { color: sourceMeta[i.name] || '#64748b' }
            }))
        },

        // 3. 月度阅片：底层面积光晕 + 堆叠柱状图 + 顶层折线
        monthlyAreaBgSeries,
        ...monthlyBarSeries,
        monthlyLineSeries,

        // 4. 热门题材偏好双维雷达图
        {
            name: '题材偏好',
            type: 'radar',
            symbolSize: 5,
            data: [
                {
                    value: typeTop8.map((i) => +Math.sqrt(i.value).toFixed(2)),
                    name: '观看总计 (部)',
                    itemStyle: { color: '#38bdf8' },
                    lineStyle: { width: 2.2, color: '#38bdf8' },
                    areaStyle: { color: 'rgba(56, 189, 248, 0.28)' }
                },
                {
                    value: typeTop8.map((i) => +Math.sqrt(i.goodCount).toFixed(2)),
                    name: '佳作数量 (≥7分)',
                    itemStyle: { color: '#34d399' },
                    lineStyle: { width: 1.8, type: 'dashed', color: '#34d399' },
                    areaStyle: { color: 'rgba(52, 211, 153, 0.20)' }
                }
            ]
        },

        // 5. 常看动画制作公司 Top 8（天空蓝流光导轨）
        ...createRankingSeries(
            '制作公司',
            studioTop8,
            1,
            2,
            '#38bdf8',
            isDarkMode ? 'rgba(56, 189, 248, 0.12)' : 'rgba(14, 165, 233, 0.12)',
            isDarkMode ? 'rgba(56, 189, 248, 0.65)' : 'rgba(14, 165, 233, 0.60)'
        ),

        // 6. 常看动画监督 Top 8（翡翠绿流光导轨）
        ...createRankingSeries(
            '动画监督',
            directorTop8,
            2,
            3,
            '#34d399',
            isDarkMode ? 'rgba(52, 211, 153, 0.12)' : 'rgba(16, 185, 129, 0.12)',
            isDarkMode ? 'rgba(52, 211, 153, 0.65)' : 'rgba(16, 185, 129, 0.60)'
        ),

        // 7. 常看主役声优 Top 8（珊瑚橙流光导轨）
        ...createRankingSeries(
            '主役声优',
            actorTop8,
            3,
            4,
            '#fb923c',
            isDarkMode ? 'rgba(251, 146, 60, 0.12)' : 'rgba(249, 115, 22, 0.12)',
            isDarkMode ? 'rgba(251, 146, 60, 0.65)' : 'rgba(249, 115, 22, 0.60)'
        )
    ]
};
```
:::

回顾这一年的片单，可以清晰地看到我“按系列连根拔起”的强迫症式补番轨迹：

年初先是把《进击的巨人》和《无头骑士异闻录》这两座大山彻底推平，顺手还补完了堪称神作的《棋魂》（今年为数不多的 9 分神作之一，另一部则是 7 月治愈心灵的 《白兔糖》）。

到了 4 月，画风突然跑偏——我一口气刷完了整整 9 期的《网球并不可笑嘛》（外加衍生作），硬生生靠着泡面番的条目数量把板垣伸和ミルパンセ送上了年度榜单。紧接着 5 到 7 月，我又一头扎进了《玉响》和《向阳素描》的温柔乡里，顺便让 SHAFT 和新房昭之连续第二年霸占了我的视野。

而真正统治了我下半年的，则是“美少女+军事/科幻”的奇妙组合：7-8 月沉迷《少女与战车》!!水岛努你啥时候出第六部:sob:!!，9-10 月又无缝衔接了《强袭魔女》全系列，10-12 月则是在《银河天使》的无厘头日常和《蔷薇少女》的哥特氛围中度过。这也直接导致我的年度耳虫榜单在下半年被战车进行曲和魔女歌曲彻底占领。

至于今年在耳机里出镜率最高的声优，**泽城美雪** 凭借《强袭魔女》、《银河天使》、《蔷薇少女》和《无头骑士异闻录》四线开花，毫无悬念地成为本年度最熟悉的声音；新谷良子、斋藤千和、花泽香菜 以及《向阳素描》四人组紧随其后，共同构成了我 2026 年的听觉记忆。

::: details 具体看过的动画（长图）
![](/assets/images/yearly-report-2026/anime-report.jpg)
:::

## 数字足迹：屏幕前的 2704 小时

::: note
本部分数据由开源时间追踪工具 [ActivityWatch](https://activitywatch.net/) 在后台静默记录并经脚本聚合生成，涵盖窗口活跃、键鼠输入与浏览器标签页等维度。
:::

这是今年全新加入的维度。以前总觉得“我好像一直在玩电脑”，但到底玩了多久、手在键盘鼠标上干了些什么，心里其实没什么数。直到把一整年的后台日志导出来可视化，我才第一次直观地看到了自己作为“赛博人类”的真实生态。

2026 年全年，我在电脑前的有效亮屏活跃时长达到了 **2711.6 小时**（折合 113.0 天，日均约 7.4 小时）。在这一年里，我的手指累计敲击键盘 **444.46 万次**（约等于敲完 1.33 套《三体》全集，累计发力堪比举起 222.23 吨重物），点击鼠标 **220.23 万次**；鼠标在桌面上累计滑动了 **93.67 公里**（相当于跑完 2.22 场全马），而滚轮滚动的等效距离更是高达 **139.61 公里**——差不多爬了 15.78 座珠穆朗玛峰。

::: echarts
```js
// 0. 手动指定年度数据文件（沿用原来的 2026 年 JSON 路径）
const dataUrl = "/Wana_blog/assets/jsons/aw-annual-2026.json";
const rawData = await fetch(dataUrl).then((res) => {
    if (!res.ok) throw new Error(`年度数据读取失败：${res.status} ${dataUrl}`);
    return res.json();
});
const dataYear = Number(rawData.year) || 2026;
if (Number(rawData.year) && Number(rawData.year) !== 2026) {
    console.warn(`[ActivityWatch] 手动指定文件的年份与 JSON 内部年份不一致：${rawData.year}`);
}
const latestCalendarDate = (rawData.calendar || []).reduce(
    (latest, record) => record.date && record.date > latest ? record.date : latest,
    ''
);

const isDarkMode = document.documentElement.getAttribute('data-theme') === 'dark';

const themeConfig = {
    textColor: isDarkMode ? '#e5e5e5' : '#334155',
    secondaryTextColor: isDarkMode ? '#94a3b8' : '#64748b',
    gapColor: isDarkMode ? '#18181b' : '#ffffff',
    emptyCellColor: isDarkMode ? '#27272a' : '#f1f5f9',
    splitLineColor: isDarkMode ? '#2e2e36' : '#e2e8f0',
    tooltipBg: isDarkMode ? 'rgba(24, 24, 27, 0.96)' : 'rgba(255, 255, 255, 0.96)',
    tooltipBorder: isDarkMode ? '#3f3f46' : '#cbd5e1',
    tooltipText: isDarkMode ? '#f4f4f5' : '#1e293b'
};

// 专为 <= 8 个分类设计的高辨识度冷暖交替色板（蓝、红、绿、橙、粉、黄、紫 + 备用青），
// 深浅模式分别优化明度；未分类固定使用独立的中性岩灰色。
const CATEGORY_COLOR_PALETTE = isDarkMode
    ? [
        '#38bdf8', // 天青蓝
        '#ef4444', // 珊瑚红
        '#22c55e', // 翡翠绿
        '#fb923c', // 活力橙
        '#f472b6', // 樱花粉
        '#facc15', // 琥珀黄
        '#a855f7', // 星云紫
        '#2dd4bf'  // 极光青（满8个非未分类时的备用色）
    ]
    : [
        '#0284c7', // 天青蓝
        '#dc2626', // 珊瑚红
        '#16a34a', // 翡翠绿
        '#ea580c', // 活力橙
        '#db2777', // 樱花粉
        '#ca8a04', // 琥珀黄
        '#7c3aed', // 星云紫
        '#0d9488'  // 极光青
    ];
const UNCATEGORIZED_COLOR = isDarkMode ? '#94a3b8' : '#64748b';

const macroSourceMap = new Map();
const registerMacroSource = (item) => {
    if (!item || (item.id === undefined && item.macroId === undefined)) return;
    const id = item.id ?? item.macroId;
    const key = String(id);
    const current = macroSourceMap.get(key) || {
        id, label: '', color: '', isUncategorized: null
    };
    const label = item.label || item.name;
    if (!current.label && label) current.label = String(label);
    const color = item.color || item.macro_color || item.macroColor;
    if (!current.color && color) current.color = String(color);
    if (typeof item.is_uncategorized === 'boolean') {
        current.isUncategorized = item.is_uncategorized;
    } else if (typeof item.isUncategorized === 'boolean') {
        current.isUncategorized = item.isUncategorized;
    }
    macroSourceMap.set(key, current);
};

(Array.isArray(rawData.macroGroups) ? rawData.macroGroups : []).forEach(registerMacroSource);
['monthlyStream', 'hourlyTide', 'macroPie'].forEach((field) => {
    (Array.isArray(rawData[field]) ? rawData[field] : []).forEach(registerMacroSource);
});
(rawData.entities || []).forEach((entity) => registerMacroSource({ id: entity.macroId }));

const macroEntries = [...macroSourceMap.values()].sort((a, b) => {
    const aNum = Number(a.id);
    const bNum = Number(b.id);
    if (Number.isFinite(aNum) && Number.isFinite(bNum)) return aNum - bNum;
    return String(a.id).localeCompare(String(b.id), 'zh-CN');
});
const isUncategorizedLabel = (label) => {
    const normalized = String(label || '').trim().toLowerCase().replace(/[ _-]+/g, '');
    return ['uncategorized', 'uncategorised', 'unclassified', 'notclassified',
        'unknown', '未分类', '未分类项', '未分类应用', '其他应用'].includes(normalized);
};

let paletteCursor = 0;
const macroMeta = Object.fromEntries(macroEntries.map((group) => {
    const label = group.label || String(group.id);
    const isUncategorized = group.isUncategorized ?? isUncategorizedLabel(label);
    const color = isUncategorized
        ? UNCATEGORIZED_COLOR
        : CATEGORY_COLOR_PALETTE[paletteCursor++ % CATEGORY_COLOR_PALETTE.length];
    return [String(group.id), {
        label,
        color,
        isUncategorized
    }];
}));
const getMacroMeta = (id) => {
    const key = String(id);
    if (macroMeta[key]) return macroMeta[key];
    const numericId = Number(id);
    const colorIndex = Number.isFinite(numericId) && numericId > 0
        ? numericId - 1
        : macroEntries.length;
    return {
        label: '未知分类',
        color: CATEGORY_COLOR_PALETTE[colorIndex % CATEGORY_COLOR_PALETTE.length],
        isUncategorized: false
    };
};

const screenWidth = window.innerWidth;
const isSmallScreen = screenWidth < 900;
const isNarrowPhone = screenWidth < 420;

const escapeHtml = (val) => String(val ?? '').replace(/[&<>"']/g, (c) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
}[c]));

const formatNumber = (value, digits = 1) =>
    Number(value || 0).toLocaleString('zh-CN', { maximumFractionDigits: digits });

// 1. 日历数据
const dayMap = {};
const calendarData = (rawData.calendar || []).map((rec) => {
    dayMap[rec.date] = rec;
    return [rec.date, Number(rec.activeHours) || 0];
});

// 日历使用固定的整数小时区间，避免分位数产生小数边界，也避免相邻色阶过于接近。
// 低时长使用浅色，确保在深色背景上也能一眼分辨少量活动。
const calendarPieces = isDarkMode
    ? [
        { gt: 0, lte: 1, label: '0~1h', color: '#bae6fd' },
        { gt: 1, lte: 3, label: '1~3h', color: '#38bdf8' },
        { gt: 3, lte: 6, label: '3~6h', color: '#3b82f6' },
        { gt: 6, lte: 9, label: '6~9h', color: '#10b981' },
        { gt: 9, lte: 12, label: '9~12h', color: '#f59e0b' },
        { gt: 12, label: '12h+', color: '#f43f5e' }
    ]
    : [
        { gt: 0, lte: 1, label: '0~1h', color: '#93c5fd' },
        { gt: 1, lte: 3, label: '1~3h', color: '#0ea5e9' },
        { gt: 3, lte: 6, label: '3~6h', color: '#2563eb' },
        { gt: 6, lte: 9, label: '6~9h', color: '#059669' },
        { gt: 9, lte: 12, label: '9~12h', color: '#d97706' },
        { gt: 12, label: '12h+', color: '#e11d48' }
    ];

// 2. 分类时长环形图和月度分类趋势：统一采用高辨识度调色板颜色。
const pieData = (rawData.macroPie || []).map((item) => {
    const meta = getMacroMeta(item.id);
    return {
        name: item.name || meta.label,
        value: Number(item.hours) || 0,
        itemStyle: { color: meta.color }
    };
});

const monthlyInput = rawData.monthlyInput || [];
const monthlyBarSeries = (rawData.monthlyStream || []).map((item) => {
    const meta = getMacroMeta(item.id);
    return {
        name: item.name || meta.label,
        type: 'bar',
        stack: 'monthTotal',
        xAxisIndex: 0,
        yAxisIndex: 0,
        barWidth: '55%',
        itemStyle: {
            color: meta.color,
            borderRadius: 1.5
        },
        data: item.data || []
    };
});
const categoryLegendNames = monthlyBarSeries.map((series) => series.name);
const monthCount = Math.max(
    monthlyInput.length,
    ...(rawData.monthlyStream || []).map((item) => (item.data || []).length),
    0
);
const monthLabels = Array.from({ length: monthCount }, (_, index) => `${index + 1}月`);

// 3. 年度应用活跃时长排行：恢复为此前的 Top 12 展示数量。
// 先升序排列，再取最高的 12 项，供 ECharts 横向条形图从上到下显示高到低。
const rankedEntities = [...(rawData.entities || [])]
    .sort((a, b) => (Number(a.activeHours) || 0) - (Number(b.activeHours) || 0))
    .slice(-12);
const rankGridTop = isSmallScreen ? 868 : 590;
const rankTitleTop = rankGridTop - 36;
const rankGridHeight = Math.max(isSmallScreen ? 290 : 315, rankedEntities.length * (isSmallScreen ? 25 : 23));
const height = rankGridTop + rankGridHeight + 34;

const ov = rawData.overview || {};

const option = {
    backgroundColor: 'transparent',
    title: [
        {
            text: `${dataYear} 年度使用概览：亮屏 ${formatNumber(ov.totalActiveHours)} 小时 · 敲击 ${formatNumber((ov.totalPresses || 0) / 10000)} 万次 · 鼠标移动 ${formatNumber(ov.mouseDistKm, 2)} 公里${latestCalendarDate ? ` · 数据截至 ${latestCalendarDate}` : ''}`,
            left: 'center',
            top: 4,
            textStyle: { color: themeConfig.textColor, fontSize: isSmallScreen ? 11.5 : 13.5, fontWeight: 'bold' }
        },
        {
            text: '分类时长占比',
            left: isSmallScreen ? '50%' : '24%',
            top: isSmallScreen ? 212 : 210,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        },
        {
            text: '月度分类时长趋势',
            left: isSmallScreen ? '50%' : '74%',
            top: isSmallScreen ? 498 : 210,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        },
        {
            text: `年度应用活跃时长排行（${rankedEntities.length} 项）`,
            left: 'center',
            top: rankTitleTop,
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        }
    ],
    visualMap: {
        type: 'piecewise',
        orient: 'horizontal',
        left: 'center',
        top: 164,
        itemWidth: 13,
        itemHeight: 9,
        itemGap: 12,
        seriesIndex: 0,
        textStyle: { color: themeConfig.secondaryTextColor, fontSize: 11.5 },
        pieces: calendarPieces
    },
    legend: {
        type: 'scroll',
        data: categoryLegendNames,
        top: isSmallScreen ? 782 : 506,
        left: 'center',
        itemWidth: 12,
        itemHeight: 8,
        itemGap: isSmallScreen ? 10 : 16,
        textStyle: { color: themeConfig.secondaryTextColor, fontSize: 13 }
    },
    tooltip: {
        trigger: 'item',
        confine: true,
        backgroundColor: themeConfig.tooltipBg,
        borderColor: themeConfig.tooltipBorder,
        textStyle: { color: themeConfig.tooltipText, fontSize: 12.5 },
        formatter: (params) => {
            if (params.seriesIndex === 0) {
                const date = params.value[0];
                const info = dayMap[date];
                if (!info || !info.activeHours) return `<b>${escapeHtml(date)}</b><br/>当日未使用电脑`;
                const meta = getMacroMeta(info.topMacro);
                const topItem = info.topItem || '无';
                return `
                <div style="line-height:1.65;">
                    <b>${escapeHtml(date)}</b> · 活跃 <b>${formatNumber(info.activeHours, 2)} h</b><br/>
                    <span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:${meta.color};margin-right:5px;"></span>主要分类: <b>${escapeHtml(meta.label)}</b><br/>
                    常用项目: <b>${escapeHtml(topItem)}</b><br/>
                    键盘敲击: <b>${(info.presses || 0).toLocaleString()}</b> | 鼠标点击: <b>${(info.clicks || 0).toLocaleString()}</b><br/>
                    鼠标移动: <b>${formatNumber(info.distMeters, 1)} m</b> | 最高标签页: <b>${info.maxTabs || 0}</b>
                </div>`;
            }
            if (params.seriesName === '分类占比') {
                return `<b>${escapeHtml(params.name)}</b><br/>全年累计: <b>${params.value} 小时</b> (${params.percent}%)`;
            }
            if (params.seriesName === '常用排行') {
                const raw = params.data.raw;
                return `
                <div style="line-height:1.6;">
                    <b>${escapeHtml(raw.name)}</b><br/>
                    活跃时长: <b>${raw.activeHours} 小时</b><br/>
                    每分钟敲击: <b>${raw.kpm}</b> | 每分钟点击: <b>${raw.cpm}</b><br/>
                    前台闲置率: <b>${raw.afkRate}%</b>
                </div>`;
            }
            return `<b>${escapeHtml(params.name)}</b><br/>${escapeHtml(params.seriesName)}: <b>${params.value} 小时</b>`;
        }
    },
    calendar: {
        range: String(dataYear),
        top: 52,
        left: isSmallScreen ? 22 : 38,
        right: isSmallScreen ? 10 : 14,
        height: 106,
        cellSize: 'auto',
        splitLine: { show: false },
        itemStyle: {
            color: themeConfig.emptyCellColor,
            borderColor: themeConfig.gapColor,
            borderWidth: 1.2
        },
        yearLabel: { show: false },
        dayLabel: { firstDay: 1, nameMap: 'ZH', color: themeConfig.secondaryTextColor, fontSize: 10 },
        monthLabel: { nameMap: 'cn', color: themeConfig.secondaryTextColor, fontSize: 10, margin: 8 }
    },
    grid: [
        {
            left: isSmallScreen ? 38 : '53%',
            right: 20,
            top: isSmallScreen ? 532 : 246,
            height: isSmallScreen ? 205 : 210
        },
        {
            left: isSmallScreen ? 95 : 120,
            right: isSmallScreen ? 35 : 45,
            top: rankGridTop,
            height: rankGridHeight
        }
    ],
    xAxis: [
        {
            type: 'category',
            gridIndex: 0,
            data: monthLabels,
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10, interval: 0 },
            axisTick: { show: false },
            axisLine: { show: false }
        },
        {
            type: 'value',
            gridIndex: 1,
            max: (val) => Math.ceil(val.max * 1.15),
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        }
    ],
    yAxis: [
        {
            type: 'value',
            gridIndex: 0,
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        },
        {
            type: 'category',
            gridIndex: 1,
            data: rankedEntities.map((entity) => entity.name),
            axisTick: { show: false },
            axisLine: { show: false },
            axisLabel: { color: themeConfig.textColor, fontSize: 11, fontWeight: 'bold' }
        }
    ],
    series: [
        {
            type: 'heatmap',
            coordinateSystem: 'calendar',
            data: calendarData,
            itemStyle: {
                borderRadius: 3.5,
                borderColor: themeConfig.gapColor,
                borderWidth: 1.2
            }
        },
        {
            name: '分类占比',
            type: 'pie',
            center: isSmallScreen ? ['50%', 348] : ['24%', 350],
            radius: isSmallScreen ? ['13%', '23%'] : ['13.5%', '25%'],
            avoidLabelOverlap: true,
            bleedMargin: 20,
            itemStyle: {
                borderRadius: 5,
                borderColor: themeConfig.gapColor,
                borderWidth: 2
            },
            label: {
                show: true,
                formatter: '{b}\n{d}%',
                fontSize: 10.5,
                lineHeight: 14,
                color: themeConfig.textColor
            },
            labelLayout: { hideOverlap: true },
            labelLine: { length: 9, length2: 11, smooth: true },
            data: pieData
        },
        ...monthlyBarSeries,
        {
            name: '常用排行',
            type: 'bar',
            xAxisIndex: 1,
            yAxisIndex: 1,
            barWidth: 14,
            itemStyle: { borderRadius: [0, 7, 7, 0] },
            label: {
                show: true,
                position: 'right',
                formatter: '{c} h',
                fontSize: 10.5,
                color: themeConfig.secondaryTextColor
            },
            data: rankedEntities.map((item) => ({
                value: item.activeHours,
                raw: item,
                itemStyle: { color: getMacroMeta(item.macroId).color }
            }))
        }
    ]
};
```
:::

把这 2711.6 小时拆开来看，我的“电脑成分”可谓一目了然：Games（696.0h）毫无悬念地摘得桂冠，Comms（456.5h）（大多是浏览网页）和 Video（455.1h）紧随其后、几乎打平，而 Anime（280.9h）、Programming（275.0h）和 Media（269.1h）（社媒）则呈现三足鼎立之势。至于除开编程之外其余的 Work（56.2h）……嗯，至少它还在图上，没有归零！

具体到单个应用，哔哩哔哩（418.7h）稳居榜首，不过高达 50.3% 的前台闲置率也暴露了它作为“电子榨菜”和“背景音”的真实身份。紧随其后的是 Firefox（378.3h）（未被分类的浏览器使用）和 masterduel（289.8h）——看来牌佬的基因依然在稳定发挥。此外，mpv（188.8h）、QQ（185.1h）、水源社区（181.5h）、VS Code（161.9h）以及网页版 Gemini（60.4h）共同撑起了我的日常。

游戏方面同样留下了不少“案发现场”：5-6 月沉迷《文明VI》，甚至在 6 月 7 日创下了单日亮屏 14.01 小时、狂点鼠标 2.2 万次、滑动 1.16 公里的“再来一回合”纪录；1 月的《弹丸论破》让我单日狂敲键盘 24.7 万次；而到了 11-12 月，《明日方舟》又成功接管了我的碎片时间。

::: echarts
```js
// 0. 手动指定年度数据文件（沿用原来的 2026 年 JSON 路径）
const dataUrl = "/Wana_blog/assets/jsons/aw-annual-2026.json";
const rawData = await fetch(dataUrl).then((res) => {
    if (!res.ok) throw new Error(`年度数据读取失败：${res.status} ${dataUrl}`);
    return res.json();
});
const dataYear = Number(rawData.year) || 2026;
if (Number(rawData.year) && Number(rawData.year) !== 2026) {
    console.warn(`[ActivityWatch] 手动指定文件的年份与 JSON 内部年份不一致：${rawData.year}`);
}
const latestCalendarDate = (rawData.calendar || []).reduce(
    (latest, record) => record.date && record.date > latest ? record.date : latest,
    ''
);

const isDarkMode = document.documentElement.getAttribute('data-theme') === 'dark';

const themeConfig = {
    textColor: isDarkMode ? '#e5e5e5' : '#334155',
    secondaryTextColor: isDarkMode ? '#94a3b8' : '#64748b',
    gapColor: isDarkMode ? '#18181b' : '#ffffff',
    splitLineColor: isDarkMode ? '#2e2e36' : '#e2e8f0',
    quadrantBgOdd: isDarkMode ? 'rgba(255, 255, 255, 0.018)' : 'rgba(15, 23, 42, 0.02)',
    quadrantBgEven: isDarkMode ? 'rgba(56, 189, 248, 0.025)' : 'rgba(56, 189, 248, 0.035)',
    quadrantLabelColor: isDarkMode ? 'rgba(148, 163, 184, 0.35)' : 'rgba(100, 116, 139, 0.45)',
    tooltipBg: isDarkMode ? 'rgba(24, 24, 27, 0.96)' : 'rgba(255, 255, 255, 0.96)',
    tooltipBorder: isDarkMode ? '#3f3f46' : '#cbd5e1',
    tooltipText: isDarkMode ? '#f4f4f5' : '#1e293b'
};

// 专为 <= 8 个分类设计的高辨识度冷暖交替色板（蓝、红、绿、橙、粉、黄、紫 + 备用青），
// 与第一张图表保持完全一致的配色映射。
const CATEGORY_COLOR_PALETTE = isDarkMode
    ? [
        '#38bdf8', // 天青蓝
        '#ef4444', // 珊瑚红
        '#22c55e', // 翡翠绿
        '#fb923c', // 活力橙
        '#f472b6', // 樱花粉
        '#facc15', // 琥珀黄
        '#a855f7', // 星云紫
        '#2dd4bf'  // 极光青（满8个非未分类时的备用色）
    ]
    : [
        '#0284c7', // 天青蓝
        '#dc2626', // 珊瑚红
        '#16a34a', // 翡翠绿
        '#ea580c', // 活力橙
        '#db2777', // 樱花粉
        '#ca8a04', // 琥珀黄
        '#7c3aed', // 星云紫
        '#0d9488'  // 极光青
    ];
const UNCATEGORIZED_COLOR = isDarkMode ? '#94a3b8' : '#64748b';

const macroSourceMap = new Map();
const registerMacroSource = (item) => {
    if (!item || (item.id === undefined && item.macroId === undefined)) return;
    const id = item.id ?? item.macroId;
    const key = String(id);
    const current = macroSourceMap.get(key) || {
        id, label: '', color: '', isUncategorized: null
    };
    const label = item.label || item.name;
    if (!current.label && label) current.label = String(label);
    const color = item.color || item.macro_color || item.macroColor;
    if (!current.color && color) current.color = String(color);
    if (typeof item.is_uncategorized === 'boolean') {
        current.isUncategorized = item.is_uncategorized;
    } else if (typeof item.isUncategorized === 'boolean') {
        current.isUncategorized = item.isUncategorized;
    }
    macroSourceMap.set(key, current);
};

(Array.isArray(rawData.macroGroups) ? rawData.macroGroups : []).forEach(registerMacroSource);
['monthlyStream', 'hourlyTide', 'macroPie'].forEach((field) => {
    (Array.isArray(rawData[field]) ? rawData[field] : []).forEach(registerMacroSource);
});
(rawData.entities || []).forEach((entity) => registerMacroSource({ id: entity.macroId }));

const macroEntries = [...macroSourceMap.values()].sort((a, b) => {
    const aNum = Number(a.id);
    const bNum = Number(b.id);
    if (Number.isFinite(aNum) && Number.isFinite(bNum)) return aNum - bNum;
    return String(a.id).localeCompare(String(b.id), 'zh-CN');
});
const isUncategorizedLabel = (label) => {
    const normalized = String(label || '').trim().toLowerCase().replace(/[ _-]+/g, '');
    return ['uncategorized', 'uncategorised', 'unclassified', 'notclassified',
        'unknown', '未分类', '未分类项', '未分类应用', '其他应用'].includes(normalized);
};

let paletteCursor = 0;
const macroMeta = Object.fromEntries(macroEntries.map((group) => {
    const label = group.label || String(group.id);
    const isUncategorized = group.isUncategorized ?? isUncategorizedLabel(label);
    const color = isUncategorized
        ? UNCATEGORIZED_COLOR
        : CATEGORY_COLOR_PALETTE[paletteCursor++ % CATEGORY_COLOR_PALETTE.length];
    return [String(group.id), {
        label,
        color,
        isUncategorized
    }];
}));
const getMacroMeta = (id) => {
    const key = String(id);
    if (macroMeta[key]) return macroMeta[key];
    const numericId = Number(id);
    const colorIndex = Number.isFinite(numericId) && numericId > 0
        ? numericId - 1
        : macroEntries.length;
    return {
        label: '未知分类',
        color: CATEGORY_COLOR_PALETTE[colorIndex % CATEGORY_COLOR_PALETTE.length],
        isUncategorized: false
    };
};

const screenWidth = window.innerWidth;
const isSmallScreen = screenWidth < 900;
const isNarrowPhone = screenWidth < 420;
const height = isSmallScreen ? (isNarrowPhone ? 1380 : 1320) : 865;

const escapeHtml = (val) => String(val ?? '').replace(/[&<>"']/g, (c) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
}[c]));

const formatNumber = (value, digits = 1) =>
    Number(value || 0).toLocaleString('zh-CN', { maximumFractionDigits: digits });

const quantile = (values, q) => {
    if (!values.length) return 0;
    const sorted = [...values].sort((a, b) => a - b);
    const position = (sorted.length - 1) * q;
    const lower = Math.floor(position);
    const upper = Math.ceil(position);
    return sorted[lower] + (sorted[upper] - sorted[lower]) * (position - lower);
};

const niceAxisMax = (value) => {
    const safeValue = Math.max(Number(value) || 0, 1);
    const magnitude = 10 ** Math.floor(Math.log10(safeValue));
    const normalized = safeValue / magnitude;
    const niceFactor = normalized <= 1 ? 1 : normalized <= 2 ? 2 : normalized <= 5 ? 5 : 10;
    return niceFactor * magnitude;
};

// 让数据主体尽量占据纵轴高度的 85%–95%，避免常规 niceAxisMax
// 将 53 个标签向上取整到 100、将约 160h 向上取整到 200h。
const compactAxisMax = (value, maxIntervals = 6) => {
    const target = Math.max(Number(value) || 0, 1) * 1.06;
    const rawStep = target / maxIntervals;
    const magnitude = 10 ** Math.floor(Math.log10(Math.max(rawStep, 1e-9)));
    const normalized = rawStep / magnitude;
    const stepFactors = [1, 1.5, 2, 2.5, 3, 4, 5, 6, 8, 10];
    const factor = stepFactors.find((candidate) => candidate >= normalized) || 10;
    const step = factor * magnitude;
    return Math.max(step, Math.ceil(target / step) * step);
};

// 1. 键鼠操作频率分布：从实体记录及其动态类别信息生成数据。
const rawEntities = (rawData.entities || [])
    .filter((entity) => !getMacroMeta(entity.macroId).isUncategorized)
    .map((entity) => ({
        ...entity,
        activeHours: Number(entity.activeHours) || 0,
        cpm: Number(entity.cpm) || 0,
        kpm: Number(entity.kpm) || 0
    }));
const entities = [...rawEntities].sort((a, b) => b.activeHours - a.activeHours);
const maxEntityHrs = Math.max(...entities.map((entity) => entity.activeHours), 1);

// 分界线使用本年度实体的第 70 百分位数计算，并限制在旧版阈值附近，
// 避免极端值或大量低频实体把分界线推到不合理的位置。
const cpmValues = entities.map((entity) => entity.cpm).filter((value) => Number.isFinite(value) && value >= 0);
const kpmValues = entities.map((entity) => entity.kpm).filter((value) => Number.isFinite(value) && value >= 0);
const maxCpm = Math.max(...cpmValues, 1);
const maxKpm = Math.max(...kpmValues, 1);
const clamp = (value, min, max) => Math.min(max, Math.max(min, value));
const clickThreshold = cpmValues.length
    ? clamp(quantile(cpmValues, 0.70), 12, 16)
    : 14;
const pressThreshold = kpmValues.length
    ? clamp(quantile(kpmValues, 0.70), 35, 45)
    : 40;

// 沿用原图的 KPM 压缩策略：120 KPM 以下线性显示，以上平方根压缩，
// 将极端 KPM 限制在图表顶部附近，避免把绝大多数应用挤在左下角。
const mapKpmToVisualY = (kpm) => {
    const value = Math.max(0, Number(kpm) || 0);
    if (value <= 120) return value;
    return Math.min(168, 120 + Math.sqrt(value - 120) * 3.5);
};
const mapVisualYToKpm = (visualY) => {
    const value = Math.max(0, Number(visualY) || 0);
    if (value <= 120) return value;
    return 120 + ((value - 120) / 3.5) ** 2;
};

// 使用高分位数而不是最大值确定横轴，减少个别异常 CPM 对全图的挤压；
// 32 CPM / 175 KPM 是旧版图表的参考范围；横轴允许随主体分布在 32–40 CPM 内微调。
const xAxisMax = clamp(niceAxisMax(quantile(cpmValues, 0.95) * 1.15), 32, 40);
const yAxisMax = 175;
const visualPressThreshold = mapKpmToVisualY(pressThreshold);

const nodes = entities.map((item, idx) => {
    const size = Math.max(12, Math.min(34, Math.sqrt(item.activeHours / maxEntityHrs) * 32));
    return {
        name: item.name,
        vx: item.cpm,
        vy: mapKpmToVisualY(item.kpm),
        size,
        raw: item,
        z: 20 + idx * 2
    };
});

// 轻量避让只改变展示坐标，不修改 tooltip 中的原始 CPM/KPM。
for (let iter = 0; iter < 55; iter++) {
    for (let i = 0; i < nodes.length; i++) {
        for (let j = i + 1; j < nodes.length; j++) {
            const a = nodes[i];
            const b = nodes[j];
            const dx = (b.vx - a.vx) * 8.5;
            const dy = (b.vy - a.vy) * 1.7;
            const dist = Math.hypot(dx, dy) || 0.1;
            const minDist = (a.size + b.size) * 0.56;
            if (dist < minDist) {
                const push = (minDist - dist) * 0.4;
                const ux = dx / dist || (j % 2 === 0 ? 0.8 : -0.8);
                const uy = dy / dist || (i % 2 === 0 ? 0.6 : -0.6);
                b.vx = Math.max(0, Math.min(xAxisMax, b.vx + (ux * push) / 8.5));
                b.vy = Math.max(0, Math.min(yAxisMax, b.vy + (uy * push) / 1.7));
            }
        }
    }
}

const scatterData = nodes.map((node) => ({
    name: node.name,
    value: [+node.vx.toFixed(2), +node.vy.toFixed(1), node.raw.activeHours],
    raw: node.raw,
    symbolSize: node.size,
    z: node.z,
    label: {
        show: true,
        position: 'top',
        formatter: node.name,
        fontSize: 10,
        color: themeConfig.textColor
    },
    itemStyle: {
        color: getMacroMeta(node.raw.macroId).color,
        opacity: 0.9,
        borderColor: themeConfig.gapColor,
        borderWidth: 1.5
    }
}));

// 2. 月度键鼠趋势
const monthlyInput = rawData.monthlyInput || [];
const monthlyStream = rawData.monthlyStream || [];
const monthCount = Math.max(
    monthlyInput.length,
    ...monthlyStream.map((item) => (item.data || []).length),
    0
);
const monthLabels = Array.from({ length: monthCount }, (_, index) => `${index + 1}月`);

// 3. 浏览器每日标签页数据。字段名 firefox 沿用统计脚本当前 JSON 输出结构。
const browserStats = rawData.firefox || {};
const tabsTrend = browserStats.tabsTrend || [];
const peak = browserStats.peakMoment || {};
const tabPeak = Math.max(...tabsTrend.map((record) => Number(record.maxTabs) || 0), 1);
const tabYMax = compactAxisMax(tabPeak);

const stripDomainFromTitle = (value) => {
    if (!value) return '';
    const cleaned = String(value).replace(/\s*-\s*Mozilla Firefox$/i, '').trim();
    const parts = cleaned.split('|').map((part) => part.trim()).filter(Boolean);
    if (parts.length > 1) {
        const nonDomain = parts.filter(
            (part) => !/([a-z0-9-]+\.)+[a-z]{2,}/i.test(part) && !/^https?:\/\//i.test(part)
        );
        if (nonDomain.length > 0) return nonDomain.join(' - ');
        return parts[parts.length - 1] || '';
    }
    return cleaned.replace(/https?:\/\/\S+/gi, '').trim();
};

const dayMap = {};
(rawData.calendar || []).forEach((record) => {
    dayMap[record.date] = record;
});

const renderTabDayTooltip = (record) => {
    if (!record) return '';
    const fullDate = record.date || '未知日期';
    const maxTabs = Number(record.maxTabs) || 0;
    const avgTabs = Number(record.avgTabs) || 0;
    const diff = (maxTabs - avgTabs).toFixed(1);
    const calInfo = dayMap[fullDate];
    const isPeakDay = Boolean(peak.date && fullDate === peak.date);
    const cleanPeakTitle = stripDomainFromTitle(peak.title);
    const topItem = calInfo ? (calInfo.topItem || '无') : '';

    return `
    <div style="line-height:1.65;">
        <b>${escapeHtml(fullDate)}</b> ${isPeakDay ? '<span style="background:#f43f5e;color:#fff;padding:1px 5px;border-radius:3px;font-size:10px;margin-left:4px;">年度峰值日</span>' : ''}<br/>
        单日最高标签: <b>${maxTabs} 个</b> ${isPeakDay && peak.time ? `(${escapeHtml(peak.time)})` : ''}<br/>
        单日平均标签: <b>${avgTabs} 个</b><br/>
        峰值与均值差: <b>+${diff} 个</b>
        ${calInfo ? `<br/>当日活跃: <b>${calInfo.activeHours ?? 0} h</b> · 常用: <b>${escapeHtml(topItem)}</b>` : ''}
        ${isPeakDay && cleanPeakTitle ? `<br/>峰值页面: <span style="opacity:0.9;">${escapeHtml(cleanPeakTitle)}</span>` : ''}
    </div>`;
};

const peakDayRecord = tabsTrend.find((record) => record.date === peak.date) || {
    date: peak.date || '',
    maxTabs: peak.maxTabs || 0,
    avgTabs: 0
};

// 4. 各时段分类活跃时长分布：小时数量及分类系列均从 hourlyTide 读取，颜色统一使用高辨识度调色板。
const rawHourlyTide = rawData.hourlyTide || [];
const hourCount = Math.max(...rawHourlyTide.map((item) => (item.data || []).length), 0);
const hourlyTide = rawHourlyTide.map((item) => {
    const meta = getMacroMeta(item.id);
    return {
        ...item,
        name: item.name || meta.label,
        color: meta.color,
        data: Array.from({ length: hourCount }, (_, hour) => Number(item.data?.[hour]) || 0)
    };
});

const hourTotals = Array.from({ length: hourCount }, (_, hour) =>
    hourlyTide.reduce((sum, item) => sum + (Number(item.data[hour]) || 0), 0)
);
const maxHourTotal = Math.max(...hourTotals, 1);
const tideYMax = compactAxisMax(maxHourTotal);
const tideGridHeight = isSmallScreen ? (isNarrowPhone ? 240 : 220) : 305;

// 每个小时细分为若干采样点；总点数随数据中的小时数量变化。
const SUB_STEPS = 4;
const interpolateSmooth = (arr) => {
    const n = arr.length;
    if (n === 0) return [];
    if (n === 1) return [Number(arr[0]) || 0];
    const out = [];
    for (let i = 0; i < n - 1; i++) {
        const p0 = Number(arr[Math.max(0, i - 1)]) || 0;
        const p1 = Number(arr[i]) || 0;
        const p2 = Number(arr[i + 1]) || 0;
        const p3 = Number(arr[Math.min(n - 1, i + 2)]) || 0;
        const segMin = Math.min(p1, p2) === 0 ? 0 : Math.max(0, Math.min(p0, p1, p2, p3));
        const segMax = Math.max(p0, p1, p2, p3);
        for (let step = 0; step < SUB_STEPS; step++) {
            if (step === 0) {
                out.push(p1);
                continue;
            }
            const t = step / SUB_STEPS;
            const t2 = t * t;
            const t3 = t2 * t;
            const value = 0.5 * (
                (2 * p1) +
                (-p0 + p2) * t +
                (2 * p0 - 5 * p1 + 4 * p2 - p3) * t2 +
                (-p0 + 3 * p1 - 3 * p2 + p3) * t3
            );
            out.push(+Math.min(segMax, Math.max(segMin, value)).toFixed(2));
        }
    }
    out.push(Number(arr[n - 1]) || 0);
    return out;
};

const densePointCount = hourCount > 0 ? (hourCount - 1) * SUB_STEPS + 1 : 0;
const denseXLabels = Array.from({ length: densePointCount }, (_, index) => {
    const hour = index / SUB_STEPS;
    return Number.isInteger(hour) ? `${hour}:00` : '';
});
const lastDenseIndex = denseXLabels.length - 1;

// 每个分类的年度总时长及峰值时段，供 tooltip 使用。
const seriesStatsMap = {};
hourlyTide.forEach((item) => {
    const values = item.data || [];
    const total = values.reduce((sum, value) => sum + (Number(value) || 0), 0);
    let peakHour = 0;
    values.forEach((value, hour) => {
        if ((Number(value) || 0) > (Number(values[peakHour]) || 0)) peakHour = hour;
    });
    seriesStatsMap[item.name] = {
        total: +total.toFixed(1),
        peakHour,
        peakVal: Number(values[peakHour]) || 0
    };
});

const tideSeries = hourlyTide.map((item) => {
    const color = item.color;
    const denseValues = interpolateSmooth(item.data || []);

    return {
        name: item.name,
        type: 'line',
        stack: 'tideTotal',
        xAxisIndex: 3,
        yAxisIndex: 4,
        smooth: false,
        showSymbol: true,
        showAllSymbol: true,
        triggerLineEvent: true,
        itemStyle: {
            color,
            opacity: 0.003,
            borderWidth: 0
        },
        lineStyle: { width: 1.3, color },
        areaStyle: { color, opacity: 0.68 },
        emphasis: {
            focus: 'series',
            scale: false,
            itemStyle: {
                color,
                opacity: 0.003,
                borderWidth: 0
            },
            areaStyle: {
                color,
                opacity: 0.88
            }
        },
        data: denseValues.map((subValue, index) => {
            const hourIndex = Math.min(hourCount - 1, Math.max(0, Math.round(index / SUB_STEPS)));
            const rawHourValue = Number(item.data[hourIndex]) || 0;
            const heightPx = tideYMax > 0 ? Math.round((subValue / tideYMax) * tideGridHeight) : 0;
            if (heightPx < 2) {
                return {
                    value: subValue,
                    hourIdx: hourIndex,
                    rawHourVal: rawHourValue,
                    symbol: 'none',
                    symbolSize: 0
                };
            }
            return {
                value: subValue,
                hourIdx: hourIndex,
                rawHourVal: rawHourValue,
                symbol: 'rect',
                symbolSize: [14, heightPx],
                symbolOffset: [0, '50%']
            };
        })
    };
});

const option = {
    backgroundColor: 'transparent',
    title: [
        {
            text: '常用应用键鼠操作频率分布',
            left: isSmallScreen ? '50%' : '25%',
            top: 6,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        },
        {
            text: `${dataYear} 年度键鼠操作趋势`,
            left: isSmallScreen ? '50%' : '75%',
            top: isSmallScreen ? 335 : 6,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        },
        {
            text: '浏览器每日标签页数量趋势',
            left: isSmallScreen ? '50%' : '25%',
            top: isSmallScreen ? 660 : 428,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        },
        {
            text: '各时段分类活跃时长分布',
            left: isSmallScreen ? '50%' : '75%',
            top: isSmallScreen ? 980 : 428,
            textAlign: 'center',
            textStyle: { color: themeConfig.textColor, fontSize: isNarrowPhone ? 11 : (isSmallScreen ? 12 : 13), fontWeight: 'bold' }
        }
    ],
    legend: [
        {
            data: ['每月键盘敲击', '每月鼠标移动'],
            left: isSmallScreen ? 'center' : '64%',
            top: isSmallScreen ? 360 : 30,
            itemWidth: 12,
            itemHeight: 8,
            textStyle: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 9 : (isSmallScreen ? 10 : 10.5) }
        },
        {
            data: ['单日最高标签', '单日平均标签'],
            left: isSmallScreen ? 'center' : '16%',
            top: isSmallScreen ? 684 : 454,
            itemWidth: 14,
            itemHeight: 8,
            textStyle: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 9 : (isSmallScreen ? 10 : 10.5) }
        },
        {
            type: 'scroll',
            data: hourlyTide.map((item) => item.name),
            left: isSmallScreen ? 'center' : '52%',
            right: isSmallScreen ? 8 : 10,
            top: isSmallScreen ? 1004 : 454,
            itemWidth: 10,
            itemHeight: 7,
            itemGap: 10,
            textStyle: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 9 : (isSmallScreen ? 10 : 10.5) }
        }
    ],
    tooltip: {
        trigger: 'item',
        confine: true,
        backgroundColor: themeConfig.tooltipBg,
        borderColor: themeConfig.tooltipBorder,
        textStyle: { color: themeConfig.tooltipText, fontSize: 12.5 },
        formatter: (rawParams) => {
            const params = Array.isArray(rawParams) ? rawParams[0] : rawParams;
            if (!params) return '';

            // 浏览器标签页峰值标记
            if (params.componentType === 'markPoint') {
                return renderTabDayTooltip(peakDayRecord);
            }

            // 浏览器每日标签页趋势
            if (
                params.seriesName === '标签页全高感应' ||
                params.seriesName === '单日最高标签' ||
                params.seriesName === '单日平均标签'
            ) {
                return renderTabDayTooltip(tabsTrend[params.dataIndex]);
            }

            // 常用应用键鼠操作频率
            if (params.seriesName === '键鼠频率') {
                const entity = params.data && params.data.raw;
                if (!entity) return '';
                const categoryName = getMacroMeta(entity.macroId).label;
                return `
                <div style="line-height:1.65;">
                    <b>${escapeHtml(entity.name)}</b> <span style="opacity:0.75;font-size:11px;">(${escapeHtml(categoryName)})</span><br/>
                    活跃时长: <b>${entity.activeHours} h</b><br/>
                    前台闲置率: <b>${entity.afkRate}%</b> (闲置 ${entity.afkHours} h)<br/>
                    每分钟敲击 (KPM): <b>${entity.kpm}</b><br/>
                    每分钟点击 (CPM): <b>${entity.cpm}</b>
                </div>`;
            }

            // 月度键鼠趋势
            if (params.seriesName === '每月键盘敲击') {
                return `<b>${escapeHtml(params.name)}</b><br/>键盘敲击: <b>${params.value ?? 0} 万次</b>`;
            }
            if (params.seriesName === '每月鼠标移动') {
                return `<b>${escapeHtml(params.name)}</b><br/>鼠标移动: <b>${params.value ?? 0} km</b>`;
            }

            // 各时段分类活跃时长分布
            const itemData = (params.data && typeof params.data === 'object') ? params.data : null;
            if (itemData && itemData.hourIdx != null) {
                const hourIndex = itemData.hourIdx;
                const value = itemData.rawHourVal ?? (Number(itemData.value) || 0);
                const totalHours = hourTotals[hourIndex] || 0;
                const share = totalHours > 0 ? ((value / totalHours) * 100).toFixed(1) : '0.0';
                return `
                <div style="line-height:1.65;">
                    <span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:${params.color};margin-right:6px;"></span><b>${escapeHtml(params.seriesName)}</b><br/>
                    时段区间: <b>${hourIndex}:00 ~ ${hourIndex}:59</b><br/>
                    该分类累计: <b>${value} 小时</b><br/>
                    时段占比: <b>${share}%</b> <span style="opacity:0.75;">(该时段总计 ${totalHours.toFixed(1)}h)</span>
                </div>`;
            }

            // 鼠标落在面积边缘时，仍显示该分类的年度汇总。
            const stats = seriesStatsMap[params.seriesName];
            if (stats) {
                return `
                <div style="line-height:1.65;">
                    <span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:${params.color};margin-right:6px;"></span><b>${escapeHtml(params.seriesName)}</b><br/>
                    全年累计活跃: <b>${stats.total} 小时</b><br/>
                    最活跃时段: <b>${stats.peakHour}:00 ~ ${stats.peakHour}:59</b> (${stats.peakVal}h)
                </div>`;
            }
            return '';
        }
    },
    grid: [
        {
            left: isSmallScreen ? 48 : 56,
            width: isSmallScreen ? '82%' : '39%',
            top: 52,
            height: isSmallScreen ? 240 : 320
        },
        {
            left: isSmallScreen ? 48 : '55%',
            right: isSmallScreen ? 42 : 45,
            top: isSmallScreen ? 392 : 60,
            height: isSmallScreen ? 225 : 312
        },
        {
            left: isSmallScreen ? 48 : 56,
            width: isSmallScreen ? '82%' : '39%',
            top: isSmallScreen ? 715 : 495,
            height: isSmallScreen ? 220 : 305
        },
        {
            left: isSmallScreen ? 48 : '55%',
            right: isSmallScreen ? 20 : 25,
            top: isSmallScreen ? 1040 : 495,
            height: tideGridHeight
        }
    ],
    xAxis: [
        {
            type: 'value',
            gridIndex: 0,
            name: '点击/分 (CPM)',
            nameLocation: 'middle',
            nameGap: 25,
            min: 0,
            max: xAxisMax,
            nameTextStyle: { color: themeConfig.secondaryTextColor, fontSize: 10.5 },
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10 }
        },
        {
            type: 'category',
            gridIndex: 1,
            data: monthLabels,
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: 10, interval: 0 },
            axisTick: { show: false },
            axisLine: { show: false }
        },
        {
            type: 'category',
            gridIndex: 2,
            data: tabsTrend.map((record) => (record.date || '').slice(5)),
            axisPointer: {
                show: true,
                type: 'line',
                snap: true,
                triggerTooltip: false,
                label: { show: false },
                lineStyle: { color: themeConfig.secondaryTextColor, type: 'dashed', width: 1 }
            },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 8 : 10, hideOverlap: true },
            axisLine: { show: false }
        },
        {
            type: 'category',
            gridIndex: 3,
            boundaryGap: false,
            data: denseXLabels,
            axisLabel: {
                color: themeConfig.secondaryTextColor,
                fontSize: 10,
                interval: (index) => index % (4 * SUB_STEPS) === 0 || index === lastDenseIndex
            },
            axisTick: {
                show: true,
                interval: (index) => index % (4 * SUB_STEPS) === 0 || index === lastDenseIndex
            },
            axisLine: { show: false }
        }
    ],
    yAxis: [
        {
            type: 'value',
            gridIndex: 0,
            name: '敲击/分 (KPM)',
            nameLocation: 'middle',
            nameGap: 36,
            min: 0,
            max: yAxisMax,
            nameTextStyle: { color: themeConfig.secondaryTextColor, fontSize: 10.5 },
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: {
                color: themeConfig.secondaryTextColor,
                fontSize: 10,
                formatter: (value) => formatNumber(mapVisualYToKpm(value), 0)
            }
        },
        {
            type: 'value',
            gridIndex: 1,
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: '#38bdf8', fontSize: 10, formatter: '{value}w' }
        },
        {
            type: 'value',
            gridIndex: 1,
            position: 'right',
            splitLine: { show: false },
            axisLabel: { color: '#fb923c', fontSize: 10, formatter: '{value}km' }
        },
        {
            type: 'value',
            gridIndex: 2,
            min: 0,
            max: tabYMax,
            splitNumber: 5,
            scale: false,
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 8 : 10 }
        },
        {
            type: 'value',
            gridIndex: 3,
            min: 0,
            max: tideYMax,
            splitNumber: 5,
            scale: false,
            splitLine: { lineStyle: { type: 'dashed', color: themeConfig.splitLineColor } },
            axisLabel: { color: themeConfig.secondaryTextColor, fontSize: isNarrowPhone ? 8 : 10, formatter: '{value}h' }
        }
    ],
    series: [
        // 左上：常用应用键鼠操作频率分布
        {
            name: '键鼠频率',
            type: 'scatter',
            xAxisIndex: 0,
            yAxisIndex: 0,
            emphasis: {
                focus: 'self',
                scale: 1.22,
                label: { show: true, fontWeight: 'bold', fontSize: 11 }
            },
            labelLayout: {
                hideOverlap: true,
                moveOverlap: 'shiftY'
            },
            markLine: {
                silent: true,
                symbol: 'none',
                label: { show: false },
                lineStyle: { type: 'dashed', color: themeConfig.secondaryTextColor, width: 1.2, opacity: 0.65 },
                data: [{ xAxis: clickThreshold }, { yAxis: visualPressThreshold }]
            },
            markPoint: {
                silent: true,
                symbol: 'roundRect',
                symbolSize: [58, 16],
                itemStyle: {
                    color: isDarkMode ? 'rgba(24, 24, 27, 0.88)' : 'rgba(255, 255, 255, 0.88)',
                    borderColor: themeConfig.splitLineColor,
                    borderWidth: 1
                },
                label: {
                    show: true,
                    color: themeConfig.secondaryTextColor,
                    fontSize: 9.5,
                    formatter: (params) => params.name
                },
                data: [
                    { name: `点击 ${formatNumber(clickThreshold, 1)}`, coord: [clickThreshold, yAxisMax * 0.78] },
                    { name: `敲击 ${formatNumber(pressThreshold, 1)}`, coord: [xAxisMax * 0.82, visualPressThreshold] }
                ]
            },
            markArea: {
                silent: true,
                data: [
                    [
                        {
                            name: '高敲击 · 低点击',
                            xAxis: 0,
                            yAxis: visualPressThreshold,
                            itemStyle: { color: themeConfig.quadrantBgEven },
                            label: {
                                show: true,
                                position: 'insideTopLeft',
                                offset: [8, 8],
                                color: themeConfig.quadrantLabelColor,
                                fontSize: 11,
                                fontWeight: 'bold'
                            }
                        },
                        { xAxis: clickThreshold, yAxis: yAxisMax }
                    ],
                    [
                        {
                            name: '高敲击 · 高点击',
                            xAxis: clickThreshold,
                            yAxis: visualPressThreshold,
                            itemStyle: { color: themeConfig.quadrantBgOdd },
                            label: {
                                show: true,
                                position: 'insideTopRight',
                                offset: [-8, 8],
                                color: themeConfig.quadrantLabelColor,
                                fontSize: 11,
                                fontWeight: 'bold'
                            }
                        },
                        { xAxis: xAxisMax, yAxis: yAxisMax }
                    ],
                    [
                        {
                            name: '低敲击 · 低点击',
                            xAxis: 0,
                            yAxis: 0,
                            itemStyle: { color: themeConfig.quadrantBgOdd },
                            label: {
                                show: true,
                                position: 'insideBottomLeft',
                                offset: [8, -8],
                                color: themeConfig.quadrantLabelColor,
                                fontSize: 11,
                                fontWeight: 'bold'
                            }
                        },
                        { xAxis: clickThreshold, yAxis: visualPressThreshold }
                    ],
                    [
                        {
                            name: '低敲击 · 高点击',
                            xAxis: clickThreshold,
                            yAxis: 0,
                            itemStyle: { color: themeConfig.quadrantBgEven },
                            label: {
                                show: true,
                                position: 'insideBottomRight',
                                offset: [-8, -8],
                                color: themeConfig.quadrantLabelColor,
                                fontSize: 11,
                                fontWeight: 'bold'
                            }
                        },
                        { xAxis: xAxisMax, yAxis: visualPressThreshold }
                    ]
                ]
            },
            data: scatterData
        },
        // 右上：月度键盘敲击柱状图
        {
            name: '每月键盘敲击',
            type: 'bar',
            xAxisIndex: 1,
            yAxisIndex: 1,
            barWidth: '42%',
            itemStyle: {
                color: 'rgba(56, 189, 248, 0.78)',
                borderRadius: [4, 4, 0, 0]
            },
            data: monthlyInput.map((month) => month.pressesWan)
        },
        // 右上：月度鼠标移动折线图
        {
            name: '每月鼠标移动',
            type: 'line',
            xAxisIndex: 1,
            yAxisIndex: 2,
            smooth: true,
            symbol: 'circle',
            symbolSize: 6,
            lineStyle: { color: '#fb923c', width: 2.5 },
            itemStyle: { color: '#fb923c' },
            data: monthlyInput.map((month) => month.distKm)
        },
        // 左下：透明感应条及浏览器标签页峰值标记
        {
            name: '标签页全高感应',
            type: 'bar',
            xAxisIndex: 2,
            yAxisIndex: 3,
            barWidth: '105%',
            barCategoryGap: '-5%',
            z: 20,
            itemStyle: { color: '#888888', opacity: 0.002 },
            emphasis: { disabled: true },
            markPoint: peak.date ? {
                z: 50,
                symbol: 'roundRect',
                symbolSize: [72, 22],
                symbolOffset: [0, -14],
                label: { fontSize: 10, color: '#fff', fontWeight: 'bold' },
                data: [{
                    name: '年度峰值',
                    coord: [peak.date.slice(5), peak.maxTabs],
                    value: `峰值 ${peak.maxTabs} 个`,
                    itemStyle: { color: '#f43f5e' }
                }]
            } : undefined,
            data: tabsTrend.map(() => tabYMax)
        },
        // 左下：单日最高标签折线
        {
            name: '单日最高标签',
            type: 'line',
            xAxisIndex: 2,
            yAxisIndex: 3,
            z: 5,
            silent: true,
            smooth: true,
            symbol: 'none',
            lineStyle: { color: '#fb923c', width: 1.8 },
            itemStyle: { color: '#fb923c' },
            areaStyle: {
                color: {
                    type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
                    colorStops: [
                        { offset: 0, color: 'rgba(251, 146, 60, 0.42)' },
                        { offset: 1, color: 'rgba(251, 146, 60, 0.02)' }
                    ]
                }
            },
            data: tabsTrend.map((record) => record.maxTabs)
        },
        // 左下：单日平均标签折线
        {
            name: '单日平均标签',
            type: 'line',
            xAxisIndex: 2,
            yAxisIndex: 3,
            z: 6,
            silent: true,
            smooth: true,
            symbol: 'none',
            lineStyle: { color: '#38bdf8', width: 1.6, type: 'dashed' },
            itemStyle: { color: '#38bdf8' },
            data: tabsTrend.map((record) => record.avgTabs)
        },
        // 右下：所有已分类时段序列动态展开
        ...tideSeries
    ]
};
```
:::

第二张图里的细节同样很有意思：

- **键鼠频率象限**：`Planet of Lana`、`Human: Fall Flat`、`Muse Dash` 和 `Celeste` 牢牢占据着“高敲击·低点击”的键盘杀手区；而 `masterduel`、`文明VI`、`明日方舟` 和 `雀魂麻将` 则是纯粹的“鼠标点点点”代表。

- **浏览器标签页囤积症**：从下半年的折线就能看出，我的标签页数量一路水涨船高，从上半年的日均个位数演变成了 10-12 月的日均近 30 个——大概是“先开着，一会儿再看”的待办清单越积越多。至于 2 月 3 日下午创下的 **53 个标签页** 年度峰值……!!至于那天下午到底在查什么神秘资料，大家还是不要悬停细看了吧!!

- **极其健康的作息**：最让我感到欣慰的是右下角的“各时段活跃分布”。凌晨 1:00 到 5:00 几乎是一片完美的空白，证明这一年我确实没有怎么熬夜。白天写代码、聊聊天，晚上 19:00 到 22:00 雷打不动地进入看番和刷视频的黄金时段，简直规律得像个模范市民。

## 开发档案：并不改变世界的轮子

2026 年的业余时间里，我依然没有停下“造轮子”的脚步。有些是为了配合今年的年度总结顺手搭的数据管线，有些则纯属突发奇想搓出来的整活工具。以下照例是本年度的“并不改变世界”开发档案。

先从今年几个相对独立的项目说起：

- **[耳虫日记（EarwormDiary）](https://github.com/WatanabeChika/EarwormDiary)**：今年迭代得最为成熟的作品。有了这个 App，每天早起记录脑内 BGM 再也不用绞尽脑汁回忆全称，或者切去音乐软件手动复制粘贴了——直接搜歌名、歌手，甚至只凭脑子里残存的半句歌词，就能精准定位到对应曲目，记录效率直线上升。除此之外，里面还集成了数据导入导出、类别统计管理，以及一键生成年度耳虫日历（没错，就是上面展示的那张长图）等实用功能。如果你也想记录耳虫现象，强烈建议一试！

- **[Wana_stalking](https://github.com/WatanabeChika/Wana_stalking)**：一个供大家实时围观我此刻正在电脑前干什么的“视奸面板”。除了当前活跃的桌面应用外，连正在播放的歌曲、键鼠操作统计也一并摊在阳光下。!!主打一个毫无隐私的赛博透明度!!

- **[AI 自动生成卡拉 OK 字幕](https://github.com/WatanabeChika/AI_karaoke_subtitles)**：同样经历了不少轮迭代的项目，核心思路是将歌曲本身的听觉元素与现有的逐句 LRC 歌词做强制对齐，从而自动生成卡拉 OK 逐字时间轴。由于平时折腾的大多是日语歌，为了攻克汉字注音的音读与训读坑，在纠错和优化上着实费了一番功夫。详细折腾过程可以移步博客：[老实打 K 轴，很枯燥吧](https://watanabechika.github.io/Wana_blog/posts/coding/maybe_useful/ai_karaoke.html)。

至于去年的主力 **[Wana_tools](https://watanabechika.github.io/Wana_tools/)**，今年倒没怎么大动干戈，只新增了一个整活向的小功能：

- **游戏王卡名句子拼接**：输入任意一句话，就能用一串游戏王卡片名称“活字印刷”出对应的句子截图。!!牌佬的赛博整活，从未止步!!

最后，还有一些记录在博客里的奇奇怪怪的小玩意儿：

- **[移动竹管，能窥见整只猎豹吗？](https://watanabechika.github.io/Wana_blog/posts/coding/maybe_useful/panorama_in_video.html)**：一个基于 OpenCV 等图像处理技术写的 mpv 脚本，可以把视频里摇镜（平移镜头）扫过的画面无缝拼接成一整张全景长图。

- **[挑战不碰鼠标玩一局《文明 VI》](https://watanabechika.github.io/Wana_blog/posts/coding/maybe_useful/civ6_cli.html)**：受 [杀戮尖塔 2 的 CLI 版本](https://github.com/wuhao21/sts2-cli) 启发，心血来潮想给《文明 VI》也搓一个纯命令行版!!才不是为了方便摸鱼!!。真动起手来才发现比想象中硬核得多：《文明 VI》内部各模块耦合度极高，信息维度又极其繁杂，光是把接口和数据理顺就耗掉了不少脑细胞；再加上命令行载体的天然限制，不仅要反复敲指令读写状态，地图也只能抽象地展示周边地块，导致每一回合都漫长到令人发指。不过成品跑起来的那一刻，确实实现了把游戏本体挂在后台、在终端里畅享!!并非畅享!!《文明 VI》的离谱体验。

## 碎片拾遗：生活的缝隙

除了上述那些大块的时间投入，2026 年的缝隙里还塞进了些什么呢？

回头翻看今年挖到的宝藏工具，我意外发现了一个颇为一致的趋势——这一年，我的数字生活似乎在全面向**“本地化”**迁徙。把数据、音乐、漫画和电子书都稳稳攥在自己硬盘里的踏实感，大概就是赛博仓鼠最后的倔强吧：

- **[ActivityWatch](https://activitywatch.net/)**：正是靠它在后台默默打工，才有了今年新增的“数字足迹”板块。纯本地存储、开源免费、插件生态也足够丰富，强烈推荐给同样有数据收集癖的朋友。

- **[MusicPlayer2](https://github.com/zhongyang219/MusicPlayer2)**：今年正式把听歌阵地从网易云音乐搬回了本地。在 Windows 平台上，它大概是功能最为丰富的本地播放器之一了（顺带一提，它的迷你模式是真的好用）。

- **[NeeView](https://neelabo.github.io/NeeView)**：本地漫画阅读器。最吸引我的其实是它支持**从右往左翻页**——别看这需求挺基础，我之前试过好几款开源阅读器，还真都做不到这一点。

- **[Readest](https://readest.com)**：本地 EPUB 阅读器。之前一直用的网页端阅读器 Flow 突然上不去了，被迫寻找替代品时偶遇了它。它的字体排版和 UI 都非常舒服，用起来很是顺手。!!某种意义上还得感谢 Flow 失联，不然可能遇不到这么合心意的工具!!

至于课外阅读……去年在这里信誓旦旦立下的“明年一定记”的 flag，今年毫无悬念地又倒了。书倒是实打实地读了，但依然没养成随手记录的习惯。唯一可以肯定的是，今年的阅读口味杂了不少：除了正经读了一些严肃文学，也顺手啃了不少轻小说……!!至于具体读了多少本，就继续当作未解之谜吧!!

……

## 结语

写到这里，2026 年的轮廓终于在这些密密麻麻的色块、曲线与吐槽中渐渐清晰了起来。

这一年，我的大脑有 91.2% 的早晨准时响起开机 BGM，干脆顺手给自己搓了个 App 来记账；在动画的异世界里待了整整 25 天，其中有 26 部不再是一个人的独角戏，而是留下了和朋友们隔着屏幕同步吐槽的夜晚；在电脑前敲下 440 多万次键盘，留下了超过 2700 小时的数字足迹，也趁着折腾各种小工具的工夫，把听歌、看书和记录数据的阵地一步步搬回了本地硬盘——哦对了，至于去年立下的“今年一定记录读书数量”的 flag，今年依旧毫无悬念地倒了。

如果把这些数据摊开来看，它们依然显得有些散乱、宅气十足，放在宏大的叙事里，大概多半会被归类为“无效时间”。但对我而言，正是这些为了解决奇奇怪怪的痛点而造的轮子、对着命令行强行打《文明 VI》的离谱瞬间、以及那些被精确量化又充满主观情绪的日常切片，拼凑出了一个无比真实而鲜活的 2026。

2026 年，依旧在成为人类的路上前进。

2027 年，也请继续保持这份折腾与记录的热情吧。