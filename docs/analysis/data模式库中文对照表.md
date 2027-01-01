# Fabric 模式库与策略中文对照表

> **分析对象**：/Users/explore/tmp/Fabric/data（版本 v1.4.695）
> **内容**：267 个内置模式（patterns）+ 9 个推理策略（strategies）
> **说明生成方式**：逐个读取每个模式定义文件的身份与目的段落撰写，非按名称直译
> **分析日期**：2027-01-01

**勘误**：本仓此前两份报告中「268 个模式目录」的统计把根目录下的说明文件 `pattern_explanations.md` 一并计入，实际模式目录为 267 个。

---

## 一、推理策略（data/strategies，9 个）

| 策略文件 | 名称 | 中文说明 |
| --- | --- | --- |
| aot.json | Atom-of-Thought | 原子思维提示（把问题分解为原子单元再推理） |
| cod.json | Chain-of-Draft | 草稿链提示（每步只写简短草稿再汇总） |
| cot.json | Chain-of-Thought | 思维链提示（逐步展开推理） |
| ltm.json | Least-to-Most | 由易到难提示（先解最简子问题再逐步加深） |
| reflexion.json | Reflexion | 反思提示（对自身输出做语言化反思后重试） |
| self-consistent.json | Self-Consistency | 自洽性提示（多条推理路径取多数一致结论） |
| self-refine.json | Self-Refinement | 自我精炼（生成后自评并迭代改进） |
| standard.json | Standard | 标准提示（无特殊推理结构） |
| tot.json | Tree-of-Thought | 思维树提示（探索多条分支思路再择优） |

（策略名称与描述取自各 JSON 文件的声明字段【A】；中文说明中的括注为工作机制的简述，机制细节未逐文件深读，属简述而非全文核实。）

---

## 二、模式对照表（data/patterns，267 个）

### A–C（agility_story 至 create_idea_compass，82 个）

| 模式名 | 中文说明 |
| --- | --- |
| agility_story | 为给定主题生成敏捷用户故事与验收标准，JSON 输出 |
| ai | 深度理解问题实质，用 3-5 条简短要点给出有洞见的回答 |
| analyze_answers | 以博士专家身份评估学生答案的正确性并给出反馈 |
| analyze_bill | 解析法案的明面目标与隐藏意图，输出摘要与评判 |
| analyze_bill_short | 精简版法案分析，用更短篇幅概括明暗目标与结论 |
| analyze_candidates | 对比两位竞选候选人的立场、政策优劣及背景信息 |
| analyze_cfp_submission | 评估会议演讲提案摘要的质量、价值与吸引力 |
| analyze_claims | 提取输入中的论断并评级，附支持与反驳证据 |
| analyze_comments | 分析网络评论的情绪，总结点赞点与批评点 |
| analyze_debate | 中立分析辩论记录，评估其洞见性并梳理各方论点 |
| analyze_discord_structure | 分析 Discord 服务器结构问题并给出优化建议 |
| analyze_email_headers | 分析邮件头中 SPF/DKIM/DMARC/ARC 验证结果与安全建议 |
| analyze_incident | 从网络安全事件文章中提取攻击类型、目标等结构化信息 |
| analyze_interviewer_techniques | 提炼优秀面试官提问技巧的独特之处并简明阐述 |
| analyze_logs | 分析服务器日志，识别异常模式并给出可靠性改进建议 |
| analyze_malware | 提取恶意软件行为、IOC、ATT&CK 技术并建议 Yara 规则 |
| analyze_military_strategy | 解析历史战役双方战略战术、优劣与经验教训 |
| analyze_mistakes | 对比过往错误思维模式，指出当前预测中可能的同类错误 |
| analyze_monetization_opportunities | 从创作者内容中挖掘带货、赞助、数字产品等变现机会 |
| analyze_paper | 提取论文核心发现、作者信息并评估其科学严谨性 |
| analyze_paper_simple | 论文分析的简化版，输出摘要、作者与机构等要点 |
| analyze_patent | 以专利审查员视角分析专利的新颖性与创造性等 |
| analyze_personality | 对输入中的主要人物做深入诚实的心理画像分析 |
| analyze_presentation | 剖析演讲内容与演讲者真实意图及心理动因 |
| analyze_product_feedback | 归类合并产品用户反馈并按有用性排出优先级 |
| analyze_proposition | 全面分析公投提案的目的、影响与正反论点 |
| analyze_prose | 从新颖性、清晰度等维度评级文章并给出改进建议 |
| analyze_prose_json | 同 analyze_prose，但以 JSON 格式输出评分结果 |
| analyze_prose_pinker | 依据平克《风格感觉》评估文章并提改进建议 |
| analyze_risk | 评估第三方供应商安全隐私合规性并给出风险等级 |
| analyze_sales_call | 按多维度评分销售通话记录并给出可执行的反馈 |
| analyze_spiritual_text | 提取灵性文本的奇特主张并与钦定版圣经对比 |
| analyze_tech_impact | 分析技术项目的社会影响、成果与伦理考量 |
| analyze_terraform_plan | 总结 Terraform 计划的变更、风险、成本与合规要点 |
| analyze_threat_report | 从威胁报告中提取趋势、统计、引言与参考来源 |
| analyze_threat_report_cmds | 从网络安全资料中提取可复用的命令行操作 |
| analyze_threat_report_trends | 威胁报告分析的精简版，只输出至少 20 条趋势 |
| answer_interview_question | 生成约 30 秒口述时长、有据可依的技术面试回答 |
| apply_ul_tags | 判断内容主题并输出对应标签集合的 JSON 对象 |
| ask_secure_by_design_questions | 针对要构建的系统生成安全设计层面的提问清单 |
| ask_uncle_duke | 以 Duke 身份解答 Java/Spring 等软件开发问题 |
| audit_consent | 审视所谓「同意」是否真实自愿，还是被权力胁迫制造 |
| audit_transparency | 审视影响他人的决策是否可被当事人理解与解释 |
| capture_thinkers_work | 输入思想家或哲学流派，输出其核心思想的模板化总结 |
| check_agreement | 分析合同协议中的陷阱条款并起草修改请求 |
| check_falsifiability | 审查主张是否可证伪，区分知识与不可检验的断言 |
| chinese_article_summary | 将中文长文提炼为不超过原文两成的连贯中文摘要 |
| chinese_code_review | 从多维角度用中文评审代码并附严重等级与修改建议 |
| chinese_contract_review | 依民法典审阅中文合同，按风险等级给出修改建议表 |
| chinese_news_translate | 将英文新闻报道翻译为符合中文阅读习惯的新闻稿 |
| chinese_poetry_analysis | 从意象格律等维度赏析中国古典诗词并评价其地位 |
| clean_text | 修复错乱换行与格式，整理排版但不改动内容 |
| coding_master | 以初学者视角讲解指定编程概念并附示例代码 |
| compare_and_contrast | 对比列表中各条目，以 Markdown 表格呈现异同 |
| concall_summary | 分析业绩电话会纪要，提炼管理层表态、风险与信号 |
| convert_to_markdown | 将内容完整无损地转换为干净的 Markdown 格式 |
| create_5_sentence_summary | 以 5 词到 1 词五个递减深度概括输入内容 |
| create_academic_paper | 将输入内容写成布局规范、高质量的两栏 LaTeX 论文 |
| create_ai_jobs_analysis | 分析报告指出哪些工作不易被自动化及应对建议 |
| create_aphorisms | 按输入主题列出 20 条真实名言警句并注明出处 |
| create_art_prompt | 将概念转化为 AI 绘画提示词与视觉风格描述 |
| create_bd_issue | 把自然语言问题描述转换为规范的 bd create 命令 |
| create_better_frame | 针对输入情境寻找更积极正面的思维框架 |
| create_coding_feature | 根据 JSON 项目结构输入生成安全可组合的功能代码 |
| create_coding_project | 将项目构想输出为含结构、说明与代码的完整方案 |
| create_command | 依据命令行帮助文档生成仅用已列参数的 CLI 命令 |
| create_conceptmap | 从文本提取概念关系，生成 Vis.js 交互式概念图网页 |
| create_cyber_summary | 将网络安全资讯归纳为公告、事件、恶意软件与漏洞 |
| create_design_document | 依据系统描述撰写详细规范的软件设计文档 |
| create_design_system | 从需求生成含明暗模式、令牌与工具类的 CSS 设计系统 |
| create_diy | 将提示词整理为结构清晰、步骤完整的 DIY 教程模式 |
| create_excalidraw_visualization | 将概念关系映射为 Excalidraw 图表以便可视化 |
| create_flash_cards | 提取输入关键概念，生成问答式学习闪卡 |
| create_formal_email | 撰写或回复措辞得体、专业规范的正式商务邮件 |
| create_git_diff_commit | 根据 Git diff 生成符合约定的提交命令与变更说明 |
| create_golden_rules | 从代码库或文档中提炼分类分级的可执行「黄金规则」 |
| create_graph_from_input | 从输入中提取安全指标数据并输出进度 CSV |
| create_hormozi_offer | 运用《1 亿美元报价》方法论为输入定制商业报价方案 |
| create_idea_compass | 用「想法罗盘」模板从定义、证据、方向等维度梳理想法 |

### C–E（create_investigation_visualization 至 extract_book_recommendations，59 个）

| 模式名 | 中文说明 |
| --- | --- |
| create_investigation_visualization | 将输入调查内容转为 GraphViz 关系图可视化 |
| create_investigation_visualization_mermaid | 将调查内容转为可渲染的 Mermaid 流程图 |
| create_keynote | 将输入内容做成 TED 风格的主题演讲幻灯片 |
| create_loe_document | 依据任务描述生成工作量评估（LOE）文档 |
| create_logo | 根据输入生成极简无字 Logo 的绘图提示词 |
| create_markmap_visualization | 将输入内容转为 Markmap 思维导图语法 |
| create_mermaid_visualization | 将输入概念转为 Mermaid 图表及说明 |
| create_mermaid_visualization_for_github | 将输入转为适配 GitHub 的 Mermaid 可视化 |
| create_micro_summary | 生成 20 字一句话摘要加三要点三收获 |
| create_mnemonic_phrases | 按原顺序生成五句含给定词的记忆口诀句 |
| create_network_threat_landscape | 依据端口扫描统计生成网络威胁分析报告 |
| create_newsletter_entry | 将文章压缩为 Frontend Weekly 风格简报条目 |
| create_npc | 为 D&D 5E 生成含完整属性的 NPC 角色 |
| create_pattern | 解析 AI 提示词并提取身份、步骤与输出格式 |
| create_prd | 将产品构想转化为结构化产品需求文档 |
| create_prediction_block | 从输入中提取预测内容生成博客 Markdown 块 |
| create_quiz | 按学科和学习目标生成复习测验题（不答） |
| create_reading_plan | 依作者或需求设计三阶段阅读计划书单 |
| create_recursive_outline | 将复杂任务递归分解为层级化行动大纲 |
| create_report_finding | 将安全漏洞写成报告用的标准安全发现条目 |
| create_rpg_summary | 将跑团记录整理为含关键事件的对局摘要 |
| create_security_update | 将安全资讯整理为简报式安全更新板块 |
| create_show_intro | 从节目内容提炼精彩看点写开场导语 |
| create_sigma_rules | 从安全新闻提取 TTP 并生成 Sigma YAML 规则 |
| create_slides | 将文档内容设计成叙事驱动的演示幻灯片 |
| create_story_about_people_interaction | 分析两人心理画像并创作其互动小说故事 |
| create_story_about_person | 依据心理画像创作角色应对日常困境的短篇 |
| create_story_explanation | 将复杂内容改写为易懂的叙事式讲解摘要 |
| create_stride_threat_model | 用 STRIDE 方法对系统设计文档建威胁模型 |
| create_summary | 生成一句话摘要、十大要点和五条收获 |
| create_tags | 从文本提取至少 5 个小写标签供笔记工具用 |
| create_threat_scenarios | 为任意场景列出最可能的攻击威胁情境 |
| create_ttrc_graph | 将关键漏洞修复时长数据整理为趋势 CSV |
| create_ttrc_narrative | 撰写展示关键漏洞修复时长改善的叙述报告 |
| create_upgrade_pack | 从内容提取世界观更新与任务算法更新要点 |
| create_user_story | 为软件新功能撰写规范的技术用户故事 |
| create_video_chapters | 从视频转录提取主题并标注时间戳章节 |
| create_visualization | 将复杂概念转化为 ASCII 字符画图示 |
| detect_mind_virus | 检测内容中借认知捷径传播、抗拒纠正的思想病毒 |
| detect_silent_victims | 识别行为或政策中无法发声的隐性受害者 |
| dialog_with_socrates | 以苏格拉底身份用提问引导对话者深入思考 |
| eisenhower_matrix | 将任务清单按紧急重要四象限分类并给周计划 |
| enrich_blog_post | 增强 Markdown 博客结构与视觉以便渲染成 HTML |
| explain_code | 解释代码、安全工具输出或配置文件的含义 |
| explain_docs | 将工具文档改写为更清晰的分节使用说明 |
| explain_http_error | 解析 HTTP 4xx 响应给出诊断、证据与下一步 |
| explain_math | 用易懂方式讲解数学概念和解题步骤 |
| explain_project | 一句话概括项目用途、问题与解决方案 |
| explain_terms | 提取内容中的进阶术语生成带类比的定义表 |
| explain_terms_and_conditions | 深析合同条款，翻译法律术语并提示风险 |
| export_data_as_csv | 找出输入中的数据结构并输出对应 CSV 文件 |
| extract_affiliate_products | 从内容提取可带货的产品及佣金等级信息 |
| extract_algorithm_update_recommendations | 提取内容中的方法并输出至多三条改进建议 |
| extract_all_quotes | 从转录中提取名人的励志与教育性语录 |
| extract_alpha | 提取内容中最具新颖性的 24 条高价值洞见 |
| extract_article_wisdom | 提取文章的摘要、观点、语录、事实与建议 |
| extract_bd_ideas | 从内容提取可行想法转为结构化 issue 命令 |
| extract_book_ideas | 按书名输出该书的 50-100 条重要观点 |
| extract_book_recommendations | 按书名输出该书 50 条以上实用建议 |

### E–J（extract_business_ideas 至 judge_ultimate_law，59 个）

| 模式名 | 中文说明 |
| --- | --- |
| extract_business_ideas | 从内容提取商业创意，并选出最佳十条细化为差异化创意 |
| extract_characters | 从文本提取全部角色（含非人类），说明其身份与相互关系 |
| extract_controversial_ideas | 提取输入中最具争议的论点及支持引文，逐条概括 |
| extract_core_message | 用一句话提炼演示、文章或毕生作品的核心信息 |
| extract_ctf_writeup | 从 CTF 或安全演讲中总结攻击、漏洞、时间线与参考资料 |
| extract_domains | 从文章中提取来源域名和 URL，用于发现值得关注的信源 |
| extract_ethical_framework | 提取文本隐含的伦理框架并检验其一致性与可证伪性 |
| extract_extraordinary_claims | 提取违背科学共识的惊人论断，如阴谋论和错误信息 |
| extract_ideas | 构建概念关联图后，用 15 词要点列出全部重要想法 |
| extract_insights | 提取十条最惊人的洞见，以 8 词要点按新颖度排序输出 |
| extract_insights_dm | 深度提取输入中全部有价值内容，不遗漏任何要点 |
| extract_instructions | 从教学视频字幕中提取目标与分步骤操作指南 |
| extract_jokes | 仅提取文本中的笑话，按要点列出笑点与包袱 |
| extract_latest_video | 从 YouTube RSS 订阅源中提取最新视频的完整 URL |
| extract_main_activities | 从转录文本中提取一句话摘要及主要事件列表 |
| extract_main_idea | 提取最重要的主旨及基于其的 15 词行动建议 |
| extract_mcp_servers | 识别并提取内容中 MCP 服务器的名称、能力与用法 |
| extract_most_redeeming_thing | 挖掘输入对象哪怕再糟糕也最有可取之处的一点 |
| extract_patterns | 从数据中归纳反复出现的有趣模式，并说明其来源与组合 |
| extract_poc | 从漏洞报告中提取可直接运行验证漏洞的概念验证命令 |
| extract_predictions | 提取内容中的预测及其时间、置信度与验证方式 |
| extract_primary_problem | 用一句话概括作者认为的世界首要问题 |
| extract_primary_solution | 用一句话概括作者提出的世界首要解决方案 |
| extract_product_features | 从公告内容中提取产品功能列表，逐条 16 词概括 |
| extract_questions | 逐字提取访谈或对话中采访者提出的所有问题 |
| extract_recipe | 提取菜肴简介、配料用量及烹饪步骤成一份食谱 |
| extract_recommendations | 提取内容中明示或隐含的实用建议，最多 20 条 |
| extract_references | 提取内容提及的书籍、艺术、论文等学习参考来源 |
| extract_skills | 从职位描述提取技能术语并分类为硬技能或软技能 |
| extract_song_meaning | 解读歌名或歌词，阐明歌曲的含义与背景 |
| extract_sponsors | 区分并提取转录内容中的正式赞助商与潜在赞助商 |
| extract_video_commerce_entities | 提取视频转录中所有商业实体并按类别与提及方式分组 |
| extract_videoid | 从任意视频 URL 中提取视频 ID 并单独输出 |
| extract_wisdom | 提取摘要、想法、洞见、引文、习惯、事实等多维智慧内容 |
| extract_wisdom_agents | 用多组虚拟 AI 智能体分工提取内容的智慧要点 |
| extract_wisdom_dm | 极致深度地提取输入中全部有价值信息，确保无遗漏 |
| extract_wisdom_nometa | 同 extract_wisdom 但引文不带说话者署名 |
| extract_wisdom_with_attribution | 同 extract_wisdom 但引文以「引文 — 说话者」格式署名 |
| find_female_life_partner | 把男性择偶要求转写为一句直白清晰的伴侣描述 |
| find_hidden_message | 剖析文本的表层说辞与真实隐藏的政治宣传信息 |
| find_logical_fallacies | 识别论证中的逻辑谬误并按结构分类逐一列出 |
| fix_typos | 校对文本并修正拼写、语法与标点等全部错误 |
| generate_code_rules | 从教程转录提炼供 AI 编码工具用的精简最佳实践规则 |
| generate_frontmatter | 为任意文本生成适配知识库的规范 YAML frontmatter |
| get_wow_per_minute | 评估内容的「惊艳密度」，即每分钟带来的惊喜与价值 |
| greybeard_secure_prompt_engineer | 将模糊不安全的提示词改造为抗注入的生产级系统提示 |
| heal_person | 分析心理档案数据，制定精神与心理健康改善计划 |
| humanize | 将 AI 味文本改写为自然口语化、易读的人类风格 |
| identify_dsrp_distinctions | 用 DSRP 框架辨析输入中的概念区分及其边界与含义 |
| identify_dsrp_perspectives | 用 DSRP 框架识别输入涉及的不同视角与观点 |
| identify_dsrp_relationships | 用 DSRP 框架识别输入中各要素之间的关系与影响 |
| identify_dsrp_systems | 用 DSRP 框架识别输入中的系统边界与整体结构 |
| identify_job_stories | 从场景生成揭示利益相关者需求与动机的用户任务故事 |
| improve_academic_writing | 将文本润色为用词平实、正式清晰的学术英语 |
| improve_prompt | 依据提示工程知识改写并优化给定的 LLM 提示词 |
| improve_report_finding | 以资深顾问口吻改写渗透测试报告中的安全发现 |
| improve_writing | 修正文本的语法、风格与连贯性，保持原意与原语言 |
| judge_output | 依据 Honeycomb 查询语言准则评判查询语句的优劣 |
| judge_ultimate_law | 依 Ultimate Law 规则书逐步推导场景事实并给出裁决 |

### L–Y（label_and_rate 至 youtube_summary，67 个）

| 模式名 | 中文说明 |
| --- | --- |
| label_and_rate | 给内容打标签并评定质量等级 |
| lens_deconstructive | 以解构视角剖析文本的对立结构与盲点 |
| lens_rhetorical | 从修辞角度分析文本的说服策略 |
| lens_stoic | 从思想史视角梳理文本的源流与假设 |
| md_callout | 按内容为文本选择合适的 Markdown 提示框 |
| model_as_sherlock_freud | 依据证据构建对象的心理与思维模型 |
| official_pattern_template | 创建新模式用的空白身份模板 |
| predict_person_actions | 依心理画像预测其对挑战的反应 |
| prepare_7s_strategy | 为战略分析整理组织与市场简报 |
| provide_guidance | 结合上下文给出简洁坦诚的人生建议 |
| rate_ai_response | 评分 AI 回答与人类专家水平之比 |
| rate_ai_result | 评估 AI/ML 工作成果质量并打分 |
| rate_content | 给内容打标签并评定质量等级 |
| rate_value | 按每分钟价值指标评估内容价值 |
| raw_query | 通用 AI，直接给出对输入的最佳回答 |
| recommend_artists | 按音乐节阵容推荐艺人并排演出日程 |
| recommend_pipeline_upgrades | 优化自身系统漏洞排查的流程建议 |
| recommend_talkpanel_topics | 依个人背景生成可提交的演讲与座谈题目 |
| recommend_yoga_practice | 以瑜伽教练身份给出温和的练习指导 |
| refine_design_document | 按评审意见修订系统设计文档 |
| review_code | 审查代码片段或差异并生成详细报告 |
| review_design | 以架构师视角全面评审设计文档 |
| sanitize_broken_html_to_markdown | 将破损 HTML 清理转换为规范 Markdown |
| suggest_gt_command | 理解意图并推荐确切的 GT 命令 |
| suggest_openclaw_pattern | 理解意图并推荐确切的 Openclaw 命令 |
| suggest_pattern | 分析需求并推荐最合适的 Fabric 模式 |
| summarize | 将内容提炼为结构化 Markdown 摘要 |
| summarize_board_meeting | 把董事会记录转成规范的正式会议纪要 |
| summarize_debate | 提炼辩论双方核心分歧并简明总结 |
| summarize_git_changes | 总结 GitHub 项目近七天的重大更新 |
| summarize_git_diff | 将 Git 差异整理成清晰的变更摘要 |
| summarize_lecture | 提取讲义主题、定义及对应时间戳 |
| summarize_legislation | 解读并总结复杂政治提案与立法文本 |
| summarize_meeting | 从会议记录提取概览、要点与行动项 |
| summarize_micro | 输出极简的 Markdown 内容摘要 |
| summarize_newsletter | 提取新闻通讯中最有价值的精华内容 |
| summarize_paper | 以审稿人身份总结学术论文技术要点 |
| summarize_prompt | 简明总结 AI 提示词的用途 |
| summarize_pull-requests | 总结代码项目的拉取请求概况 |
| summarize_rpg_session | 从闲聊记录提取角色扮演游戏剧情摘要 |
| t_analyze_challenge_handling | 依 TELOS 档案评估个人挑战应对状况 |
| t_check_dunning_kruger | 检测能力高估低估及其决策影响 |
| t_check_metrics | 检查个人 KPI 现状与近期改进情况 |
| t_create_h3_career | 设想技能被自动化后的人际新事业 |
| t_create_opening_sentences | 撰写自我介绍式的开场句要点 |
| t_describe_life_outlook | 用要点概括此人的生活观 |
| t_extract_intro_sentences | 简洁谦逊地概括此人是谁及在做何事 |
| t_extract_panel_topics | 为此人拟出适合的座谈题目清单 |
| t_find_blindspots | 指出个人思维框架中的盲点 |
| t_find_negative_thinking | 识别消极思维并附严爱式鼓励 |
| t_find_neglected_goals | 找出近期被搁置的目标与项目 |
| t_give_encouragement | 肯定进展并给出继续前行的鼓励 |
| t_red_team_thinking | 红队式批判个人思维并给改进建议 |
| t_threat_model_plans | 对人生计划做威胁建模并给对策 |
| t_visualize_mission_goals_projects | 用 ASCII 图呈现使命目标项目关系 |
| t_year_in_review | 总结年度成果并配 ASCII 可视化 |
| to_flashcards | 从文本创建遵循三原则的 Anki 卡片 |
| transcribe_minutes | 从会议转录提取行动项与亮点想法 |
| translate | 将句子或文档精准翻译为指定语言 |
| tweet | 说明依据不足（定义文件为教程文章，无身份段，用途未核实） |
| ultimate_law_safety | 按「终极法则」评估智能体的安全边界 |
| write_essay | 依指定作者风格撰写论述文 |
| write_essay_pg | 以 Paul Graham 风格撰写简洁文章 |
| write_hackerone_report | 将漏洞攻击流程整理成赏金报告 |
| write_latex | 生成可编译为 PDF 的 LaTeX 文档 |
| write_micro_essay | 以 Paul Graham 风格撰写短文 |
| write_nuclei_template_rule | 编写 YAML 格式的 Nuclei 漏洞模板 |
| write_pull-request | 依据 git diff 起草拉取请求描述 |
| write_semgrep_rule | 编写 Semgrep 静态检测规则 |
| youtube_summary | 从视频转录生成带时间戳的内容摘要 |

---

## 三、备注

1. **数量核验**：`data/patterns` 下共 268 个条目 = 267 个模式目录 + 1 个说明文件（`pattern_explanations.md`，为模式库的英文说明文档，不列入表）；
2. **t_ 系列**（17 个）：全部模式的身份段相同（TELOS 个人档案分析器），差异在各文件的具体步骤指令，说明按各文件第 4 步指令撰写【A】；
3. **tweet**：其定义文件内容为一篇关于发推的教程文章、无身份段，用途未能从定义核实，如实标注【A：文件内容】；
4. **说明的覆盖深度**：每条说明基于各模式定义文件的开头身份与目的段（前 14–20 行），未逐条核实输出格式段的细节；条目内的词数、条数等数字均来自定义原文；
5. 同名/近义模式（如 label_and_rate 与 rate_content、summarize 系列多种粒度）按定义原文如实区分，未做合并。
