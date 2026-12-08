<!DOCTYPE html>
<html lang="sw">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Joyce & Kendrick - Love Stories</title>
        <style>
            body {
                background: rgb(3, 35, 5);
                display: flex;
                justify-content: center;
                align-items: center;
                min-height: 100vh;
                margin: 0;
                padding: 20px;
                font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            }

            /* --- SEHEMU YA LOGIN (MUUNDO WAKO) --- */
            #div2 {
                background-color: rgb(122, 6, 131);
                padding: 15px;
                margin: auto;
            }

            form {
                background-color: rgb(213, 207, 207);
                width: 420px;
                min-height: 360px;
                padding: 20px;
                margin: auto;
                display: flex;
                flex-direction: column;
                justify-content: center;
                align-items: center;
                text-align: center;
                border-style: double;
                border-color: rgba(210, 39, 145, 0.5);
                border-width: 10px;
            }

            p.kichwa {
                color: blueviolet;
                text-decoration: underline;
                font-weight: bold;
                font-size: 18px;
                margin-bottom: 20px;
            }

            input {
                background-color: rgb(246, 243, 244);
                color: coral;
                border-color: rgb(213, 10, 169);
                border-width: 4px;
                border-style: double;
                text-align: center;
                padding: 8px;
                width: 230px;
                margin-bottom: 12px;
                box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
            }

            input:hover {
                background-color: #1a0a81;
                color: white;
            }

            button {
                color: white;
                background-color: chocolate;
                padding: 8px 22px;
                border: none;
                cursor: pointer;
                font-weight: bold;
                margin-top: 6px;
                font-size: 14px;
                border-radius: 4px;
            }

            button:hover {
                background-color: #1a0a81;
            }

            #matokeo {
                margin-top: 14px;
                font-weight: bold;
                font-size: 14px;
            }

            /* --- UKURASA WA LOVE STORY --- */
            #loveStoryPage {
                display: none;
                background-color: #fff0f5;
                border: 8px double #b30059;
                max-width: 780px;
                width: 100%;
                padding: 30px;
                border-radius: 14px;
                box-shadow: 0 12px 35px rgba(0, 0, 0, 0.7);
                color: #2b121e;
            }

            .story-header {
                text-align: center;
                border-bottom: 2px solid #ff80b3;
                padding-bottom: 15px;
                margin-bottom: 20px;
            }

            .story-header h1 {
                color: #99004d;
                margin: 0 0 6px 0;
                font-size: 28px;
            }

            .story-header p {
                margin: 0;
                color: #660033;
                font-style: italic;
            }

            /* Vitufe vya kuchagua hadithi */
            .story-tabs {
                display: flex;
                justify-content: center;
                gap: 10px;
                margin-bottom: 20px;
                flex-wrap: wrap;
            }

            .tab-btn {
                background-color: #d63384;
                color: white;
                padding: 8px 16px;
                border-radius: 20px;
                font-size: 13px;
            }

            .tab-btn.active {
                background-color: #59002d;
                box-shadow: 0 0 8px rgba(179, 0, 89, 0.6);
            }

            .story-content {
                background-color: #ffffff;
                border-left: 6px solid #cc0066;
                padding: 25px;
                border-radius: 8px;
                box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
                line-height: 1.8;
                font-size: 16px;
            }

            .story-content h2 {
                color: #99004d;
                margin-top: 0;
                border-bottom: 1px dashed #ffb3d1;
                padding-bottom: 8px;
            }

            .quote-box {
                background-color: #fff5f8;
                border-left: 4px solid #ff4d94;
                padding: 12px 15px;
                margin: 15px 0;
                font-style: italic;
                color: #800040;
            }

            .footer-actions {
                display: flex;
                justify-content: space-between;
                align-items: center;
                margin-top: 20px;
            }

            .logout-btn {
                background-color: #4d0026;
            }
        </style>
    </head>
    <body>

        <!-- SEHEMU YA 1: LOGIN FORM -->
        <div id="div2">
            <form id="fomuYangu">
                <p class="kichwa">Enter your username and Password correctly</p>
                
                <input type="text" id="user" name="username" placeholder="Username" />
                <input type="password" id="pass" name="password" placeholder="Password" />
                
                <button type="button" onclick="get()">Login</button>

                <div id="matokeo"></div>
            </form>
        </div>

        <!-- SEHEMU YA 2: UKURASA WA LOVE STORY -->
        <div id="loveStoryPage">
            <div class="story-header">
                <h1>❤️ Joyce & Kendrick: Love Stories ❤️</h1>
                <p>Hadithi za kweli za mapenzi, subira, na ahadi ya milele</p>
            </div>

            <!-- Vitufe vya kubadilisha hadithi -->
            <div class="story-tabs">
                <button type="button" class="tab-btn active" onclick="onyeshaStory(1, this)">Sura ya 1: Mvua ya Jioni</button>
                <button type="button" class="tab-btn" onclick="onyeshaStory(2, this)">Sura ya 2: Barua ya Usiku</button>
                <button type="button" class="tab-btn" onclick="onyeshaStory(3, this)">Sura ya 3: Machweo ya Pwani</button>
            </div>

            <!-- Hadithi ya 1 -->
            <div id="story1" class="story-content">
                <h2>Sura ya 1: Mvua ya Jioni na Tabasamu la Kwanza</h2>
                <p>
                    Ilikuwa jioni ya utulivu jijini Dar es Salaam wakati mawingu mazito yalipotanda na mvua nyepesi kuanza kunyesha ghafla. <strong>Joyce</strong> alisimama chini ya paa la duka dogo la vitabu akisubiri mvua ipungue, huku akishika madaftari yake kifuani yasipate maji. Alikuwa amechoka baada ya pilikapilika za kutwa nzima, na alifikiria jinsi atakavyofika nyumbani.
                </p>
                <p>
                    Dakika chache baadaye, kijana mmoja mtanashati mwenye tabasamu la upole alisimama pembeni yake akiwa ameshika mwavuli mkubwa wa bluu. Alikuwa ni <strong>Kendrick</strong>. Alimtazama Joyce kwa heshima kisha akasema kwa sauti tulivu, <em>"Habari yako. Inaonekana mvua hii haina mpango wa kuisha mapema; kama hutojali, mwavuli wangu unatutosha sote wawili nikusindikize mpaka kituoni."</em>
                </p>
                <div class="quote-box">
                    "Wakati mwingine upendo hauji kwa kelele kubwa; huja kama mwavuli mmoja katikati ya mvua ya jioni."
                </div>
                <p>
                    Joyce alitabasamu na kukubali. Walipokuwa wakitembea taratibu chini ya mwavuli huo mmoja, mazungumzo yao yalivutia kana kwamba walikuwa wamefahamiana kwa miaka mingi. Walipofika kituoni, Kendrick alimuomba namba ya simu ili ahakikishe amefika salama. Usiku huo, ujumbe wa kwanza wa Kendrick uliingia kwenye simu ya Joyce—na huo ndio ulikuwa mwanzo wa hadithi yao nzuri isiyosahaulika.
                </p>
            </div>

            <!-- Hadithi ya 2 -->
            <div id="story2" class="story-content" style="display: none;">
                <h2>Sura ya 2: Barua Ndogo Kwenye Kitabu cha Kumbukumbu</h2>
                <p>
                    Miezi minane baada ya penzi lao kuchanua, <strong>Kendrick</strong> alipata safari ya kikazi iliyomlazimu kwenda mkoani kwa wiki tatu. Kwa <strong>Joyce</strong>, siku hizo zilionekana ndefu kuliko kawaida kwa sababu alikuwa amezoea kumuona Kendrick kila jioni wakicheka na kupanga mipango yao ya baadaye.
                </p>
                <p>
                    Usiku uliotangulia safari, Kendrick alimtembelea Joyce nyumbani kwake. Walikunywa chai pamoja huku wakikumbushana matukio yao ya kwanza. Kendrick alipokuwa anaondoka, aliacha kitabu kidogo cha mashairi mezani bila Joyce kujua. Asubuhi iliyofuata, Joyce alipokifungua kitabu hicho, alikuta kikaratasi kilichoandikwa kwa mwandiko nadhifu wa Kendrick:
                </p>
                <div class="quote-box">
                    "Joyce wangu, hata umbali ukitutenganisha kwa kilomita nyingi, moyo wangu hubaki nyumbani kwako. Kila nikiona nyota usiku, najua tunatazama anga moja. Nakupenda leo kuliko jana, na kesho nitakupenda zaidi."
                </div>
                <p>
                    Joyce alishika karatasi hiyo karibu na moyo wake huku machozi ya furaha yakimlenga. Aligundua kuwa Kendrick hakuwa tu mpenzi wake, bali alikuwa rafiki wa kweli anayejua thamani ya kumfanya mwanamke ajisikie salama na kupendwa hata akiwa mbali.
                </p>
            </div>

            <!-- Hadithi ya 3 -->
            <div id="story3" class="story-content" style="display: none;">
                <h2>Sura ya 3: Ahadi Chini ya Mwanga wa Machweo</h2>
                <p>
                    Siku ya kumbukumbu ya mwaka mmoja tangu walipokutana kwenye mvua, <strong>Kendrick</strong> alimwandalia <strong>Joyce</strong> mtoko maalum ufukweni jioni. Upepo mwanana wa bahari ulikuwa ukivuma taratibu huku jua likizama na kupaka anga rangi ya dhahabu na waridi.
                </p>
                <p>
                    Walipokuwa wakitembea kando ya maji wakiwa wameshikana mikono, Kendrick alisimama, akamgeukia Joyce na kumtazama machoni. Alimshika mikono yote miwili na kusema kwa sauti iliyojaa hisia za dhati:
                </p>
                <div class="quote-box">
                    "Joyce, mwaka huu mmoja na wewe umenifundisha maana halisi ya furaha. Sitaki tuwe wapenzi wa msimu; nataka niwe mwandani wako katika kila hatua ya maisha—kwenye kicheko, kwenye changamoto, na mpaka uzeeni. Je, utaniruhusu niendelee kuandika sura zote zijazo za maisha yangu na wewe?"
                </div>
                <p>
                    Joyce alitabasamu kwa upole, akamkumbatia Kendrick kwa nguvu na kumnong'oneza, <em>"Ndiyo Kendrick, moyo wangu ulishachagua kuwa na wewe tangu siku ile ya mwavuli wa bluu."</em> Chini ya mwanga huo wa machweo, walikumbatiana huku mawimbi ya bahari yakishuhudia ahadi yao ya milele.
                </p>
            </div>

            <div class="footer-actions">
                <span id="karibuUser" style="color: #99004d; font-weight: bold;"></span>
                <button type="button" class="logout-btn" onclick="logout()">Toka (Logout)</button>
            </div>
        </div>

        <!-- JAVASCRIPT -->
        <script>
            function get() {
                let username = document.getElementById("user").value.trim().toLowerCase();
                let password = document.getElementById("pass").value.trim();
                let ujumbe = document.getElementById("matokeo");

                if (username === "" || password === "") {
                    ujumbe.style.color = "darkorange";
                    ujumbe.innerText = "Tafadhali jaza Username na Password zote!";
                    return;
                }

                // Mtumiaji anaweza kuingia kwa 'joyce', 'kendrick', au 'admin' na password '1234'
                if ((username === "joyce" || username === "kendrick" || username === "admin") && password === "1234") {
                    ujumbe.style.color = "green";
                    ujumbe.innerText = "Umefanikiwa! Tunafungua Love Story ya Joyce & Kendrick...";

                    // Herufi ya kwanza iwe kubwa kwenye salamu
                    let jinaKubwa = username.charAt(0).toUpperCase() + username.slice(1);
                    document.getElementById("karibuUser").innerText = "Karibu kusoma, " + jinaKubwa + "!";

                    setTimeout(function() {
                        document.getElementById("div2").style.display = "none";
                        document.getElementById("loveStoryPage").style.display = "block";
                    }, 600);
                } else {
                    ujumbe.style.color = "red";
                    ujumbe.innerText = "Umekosea! Tumia username: joyce (au kendrick) na password: 1234";
                }
            }

            // Function ya kubadilisha kati ya Sura ya 1, 2, na 3
            function onyeshaStory(namba, kitufe) {
                document.getElementById("story1").style.display = "none";
                document.getElementById("story2").style.display = "none";
                document.getElementById("story3").style.display = "none";

                document.getElementById("story" + namba).style.display = "block";

                // Ondoa rangi ya active kwenye vitufe vyote kisha weka kwenye kilichobonyezwa
                let vitufe = document.querySelectorAll(".tab-btn");
                vitufe.forEach(btn => btn.classList.remove("active"));
                kitufe.classList.add("active");
            }

            function logout() {
                document.getElementById("loveStoryPage").style.display = "none";
                document.getElementById("div2").style.display = "block";
                document.getElementById("user").value = "";
                document.getElementById("pass").value = "";
                document.getElementById("matokeo").innerText = "";
            }
        </script>
    </body>
</html>
