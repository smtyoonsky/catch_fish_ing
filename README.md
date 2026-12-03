# 갯것 대백과

낚시·해루질·다이빙·갯벌 체험을 다루는 바다생물 채집 백과사전. 순수 HTML 한 장으로 동작하며 서버가 필요 없습니다.

- `fishing_catch.html` — 실제 페이지 본문
- `index.html` — GitHub Pages 루트 주소(`/`)로 접속했을 때 `fishing_catch.html`로 자동 이동시켜주는 리다이렉트 파일

## GitHub Pages로 배포하는 법

1. GitHub에서 새 저장소를 만듭니다 (예: `catch-fish-ing`). Public으로 만들어야 링크를 아무나 볼 수 있습니다.
2. 이 폴더의 파일을 그 저장소에 푸시합니다.
   - **GitHub Desktop을 쓰는 경우**: `File → Add local repository`로 이 폴더(`C:\Users\beyon\catch_fish_ing`)를 추가하고, `Publish repository` 버튼을 누르면 됩니다.
   - **명령줄을 쓰는 경우**:
     ```bash
     git remote add origin https://github.com/<내계정>/<저장소이름>.git
     git branch -M main
     git push -u origin main
     ```
3. GitHub 저장소 페이지에서 **Settings → Pages**로 들어갑니다.
4. **Source**를 `Deploy from a branch`로, **Branch**를 `main` / `/(root)`로 설정하고 저장합니다.
5. 1~2분 뒤 `https://<내계정>.github.io/<저장소이름>/` 주소로 접속하면 바로 사이트가 열립니다 (`index.html`이 `fishing_catch.html`로 자동 이동시켜 줍니다).
6. 이후 내용을 수정하면 같은 폴더에서 다시 커밋·푸시만 하면 몇 분 내로 사이트에 반영됩니다.

## 사진 출처 (Wikimedia Commons)

`images/` 폴더의 사진은 모두 Wikimedia Commons의 퍼블릭도메인 또는 CC BY / CC BY-SA 라이선스 사진입니다. 페이지 안 각 사진 캡션에도 동일하게 표기되어 있습니다.

| 파일 | 작가 | 라이선스 | 원본 |
|---|---|---|---|
| hero-sokcho.jpg | Junho Jung / Caspian blue | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Korea-Sokcho-Daepo_Port-Breakwater-01.jpg) |
| fishing-yulrim.jpg | Smiley.toerist | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Vissers_in_Yulrim.jpg) |
| fishing-rod-hand.jpg | Santeri Viinamäki | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Hand_Holding_Fishing_Rod_01.jpg) |
| harbour-busan.jpg | Svwmal | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:South_Korea_Busan_harbour.jpg) |
| mudflat-daebudo.jpg | Shinae Hyun | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Daebudo%27s_sea_at_low_tide.JPG) |
| diving-haenyeo-ulsan.jpg | hojusaram | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Korea-Ulsan-Haenyeo-01.jpg) |
| diving-haenyeo-jeju.jpg | karendotcom127 | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Korea-Jeju-Haenyeo-05.jpg) |
| tidalflat-mudsledge.jpg | Dagamja | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Koreanmudsledge.jpg) |
| tidalflat-dolsan-oyster.jpg | Smiley.toerist | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Oesterkwekerijen_in_Korea_I.jpg) |
| species-crab.jpg | Franz Anthony | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Portunus_trituberculatus_56277269.jpg) |
| species-octopus.jpg | Ulrich Walder | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Long_arm_octopus_(Octopus_minor).jpg) |
| species-clam.jpg | (작가 정보 없음) | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Ruditapes_philippinarum.jpg) |
| species-abalone.jpg | Jan Delsing | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Haliotis_discus_hannai_001.jpg) |
| species-turban.jpg | James St. John | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Turbo_cornutus_(horned_turban_snail)_2_(25031884946).jpg) |

| type-ice-hwacheon.jpg | 김선주 / KOCIS | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Hwacheon_Sancheoneo_Ice_Festival_01_(52620586388).jpg) |
| type-kayak.jpg | Thomas & Dianne Jones | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Kayak_fishing_at_Okmulgee_Lake.jpg) |
| type-boat.jpg | Tudor Washington Collins / Auckland War Memorial Museum | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Man_fishing_from_a_chair_on_a_boat_(AM_79181-1).jpg) |
| type-lure-casting.jpg | Virginia State Parks staff | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Casting_Practice_(7335756432).jpg) |
| type-surfcast.jpg | Kgbo | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Woorim_Beach_Surf_fishing.jpg) |
| diving-gear.jpg | Ahmad Faiz Mustafa | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Scuba_Diver_-_Ahmad_Faiz_Mustafa.jpg) |
| species-flounder.jpg | Daiju Azuma | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Paralichthys_olivaceus.jpg) |
| species-flatfish2.jpg | Ryan Hodnett | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Pleuronectinae_-_Kvinnherad,_Norway_2021-07-29.jpg) |
| species-hairtail.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Trichiurus_lepturus_by_OpenCage.jpg) |
| species-mackerel.jpg | Kevin Poh | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Narrow-barred_Spanish_Mackerel.jpg) |
| species-blackporgy.jpg | TMDSA | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Acanthopagrus_schlegelii.JPG) |
| species-shrimp.jpg | Punnatorn Thepsuwanworn | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Fleshy_prawns.jpg) |
| species-seacucumber.jpg | harum.koh | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Japan_sea_animal,_Apostichopus_japonicus.jpg) |
| species-urchin.jpg | Peter Southwood | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Sea_urchin_on_deep_reef_DSC00056.JPG) |
| species-oyster.jpg | Guido | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Pacific_oysters.jpg) |
| species-mussel.jpg | Andreas Trepte | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Blue_mussel_Mytilus_edulis.jpg) |
| hazard-jellyfish.jpg | Nicola | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Jellyfish_(22155766231).jpg) |
| hazard-stingray.jpg | Philippe Guillaume | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Common_stingray_tenerife.jpg) |
| hazard-pufferfish.jpg | Totti | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Takifugu_rubripes_AQUAS.jpg) |
| species-crab2.jpg | (업로더 표기만 확인) | CC BY-SA 3.0 / GFDL | [Commons](https://commons.wikimedia.org/wiki/File:Charybdis_japonica.jpg) |
| species-surfclam.jpg | Anonymous Powered | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Mactra_veneriformis.jpg) |
| species-bigfinsquid.jpg | harum.koh | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Bigfin_Reef_Squid_(Sepioteuthis_lessoniana)_(16063247395).jpg) |
| species-cuttlefish.jpg | Bernard DUPONT | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Golden_Cuttlefish_(Sepia_esculenta)_(8475830927).jpg) |
| species-webfootoctopus.jpg | Totti | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Amphioctopus_fangsiao_NIFREL1.jpg) |
| species-commonoctopus.jpg | Paul Asman and Jill Lenoble | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Common_octopus_Octopus_vulgaris_(4681010396).jpg) |
| hazard-blueringedoctopus.jpg | Rickard Zerpe | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Greater_blue-ringed_octopus_(Hapalochlaena_lunulata)_(16219454856).jpg) |
| species-fatcod.jpg | Daiju Azuma | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Hexagrammos_otakii.jpg) |
| species-greenling.jpg | Jjw | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Hexagrammos_agrammus_catched_at_Jeju_Island.jpg) |
| species-filefish.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Thamnaconus_modestus_by_OpenCage.jpg) |
| species-filefish2.jpg | りなべる | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Stephanolepis_cirrhifer_112109251.jpg) |
| species-mackerel2.jpg | Ruff tuff cream puff | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Scomber_japonicus_San_Diego.jpg) |
| species-mackerel3.jpg | Brian Gratwicke | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Scomber_australasicus_-_IMG_9102.jpg) |
| hazard-conesnail.jpg | James St. John | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Conus_geographus_(geography_cone_snail)_1_(24422159755).jpg) |
| species-mudsnail.jpg | harum.koh | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Semisulcospira_libertina.jpg) |
| hazard-mittencrab.jpg | Christian Fischer | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:EriocheirSinensis1.jpg) |
| hazard-catfish.jpg | Huangdan2060 | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Yellow_catfish_Pelteobagrus_fulvidraco_1.JPG) |
| type-jigging.jpg | Roswaldox | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Rafajigging.jpg) |
| type-freshwater.jpg | Epop | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Batterie_carpe.JPG) |
| type-fly.jpg | Aupio | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:투핸드_플라이_캐스팅.jpg) |
| gear-swivel.jpg | Ra Boe | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Angeln_zubehoer_wirbel_01.jpg) |
| gear-hooksinker.jpg | Riquix | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Angelhaken_mit_Gewicht.jpg) |
| gear-sinkers.jpg | Junyu-K | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:202510_Fishing_sinkers_(Close-up_photography_from_Taiwan).jpg) |
| handling-fillet.jpg | Savannah Rivka | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Fish_filleting_in_Japan_(3).jpg) |
| species-damgeombari.jpg | (작가 정보 없음) | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Niphon_spinosus_Takeshima.jpg) |
| species-jabari.jpg | KENPEI | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Epinephelus_bruneus1.jpg) |
| species-neungseongeo.jpg | Totti | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Epinephelus_septemfasciatus_Kaikyokan.jpg) |
| species-redseabream.jpg | Miya | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Pagrus_major_Red_seabream_ja01.jpg) |
| species-seabass.jpg | Σ64 | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Lateolabrax_japonicas_01.jpg) |
| species-rockfish.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Sebastes_schlegelii_by_OpenCage.jpg) |
| species-bolark.jpg | Daiju Azuma | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Sebastes_Inermis.jpg) |
| species-bass.jpg | Sam Stukel / USFWS | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Largemouth_Bass_(Micropterus_salmoides)_June_2023_(cropped).jpg) |
| species-gizzardshad.jpg | 四葉亭四迷 | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Konosirus_punctatus.JPG) |
| species-mullet.jpg | buku2photo | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Mugil_cephalus_01.jpg) |
| species-amberjack.jpg | りなべる | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Seriola_quinqueradiata.jpg) |
| species-yellowtail.jpg | Hugues Evano / IFREMER | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Seriole_(Seriola_lalandi)_(Ifremer_00762-87437).jpg) |
| species-halfbeak.jpg | Kwun H, Park J, Kim H, Kim J, Park H | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Hyporhamphus_sajori.jpg) |
| species-snowcrab.jpg | Takaaki Nishioka | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Chionoecetes_opilio.jpg) |
| species-mudcrab.jpg | ふうけ | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Helice_tridens.jpg) |
| species-hardclam.jpg | Almandine | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Meretrix_lusoria.jpg) |
| species-razorclam.jpg | (작가 정보 없음) | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Solen_strictus.jpg) |
| species-cockle.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Fulvia_mutica_by_OpenCage.jpg) |
| species-penshell.jpg | harum.koh | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Japan_sea_animal,_Rough_Penshell_(Atrina_pectinata)_(15587024877).jpg) |
| species-hijiki.jpg | merec0 | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:%E3%83%92%E3%82%B8%E3%82%AD_Sargassum_fusiforme_(52401230327).jpg) |
| species-spoonworm.jpg | Popolon | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Urechis_unicinctus.jpg) |
| species-crucian.jpg | Etrusko25 | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Carassius_auratus_Italy.jpg) |
| species-mirrorcarp.jpg | Sam Stukel / USFWS | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Common_Carp_(Cyprinus_carpio)_Mirror_Variety.jpg) |
| hazard-catfishball.jpg | Jens Petersen | CC BY 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Catfish_ball.jpg) |
| type-rockshore.jpg | Thomas Lefebvre | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Fishing_on_the_rocky_shore_(Unsplash).jpg) |
| species-minu.jpg | Sadopaul | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Miichthys_miiuy_at_Sinan_in_2026_(1).jpg) |
| species-byeongeo.jpg | Biswarup Ganguly | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Pampus_argenteus_20020400.jpg) |
| species-chamjogi.jpg | 국립국어원 | CC BY-SA 2.0 KR | [Commons](https://commons.wikimedia.org/wiki/File:Larimichthys_polyactis.jpg) |
| species-daegu.jpg | David Csepp / NOAA | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:Pacific_cod_Gadus_macrocephalus.jpg) |
| species-myeongtae.jpg | Σ64 | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Gadus_chalcogrammus_01.jpg) |
| species-yeolgi.jpg | Totti | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Sebastes_thompsoni_Asamushi4.jpg) |
| species-jeongaengi.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Trachurus_japonicus.jpg) |
| species-ssogari.jpg | Gaeho77 | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Siniperca_scherzeri,_Danyang.jpg) |
| species-megi.jpg | Ryosuke Hosoi | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Silurus.jpg) |
| species-baemjangeo.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Anguilla_japonica.jpg) |
| species-pirami.jpg | OpenCage | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Zacco_platypus_by_OpenCage.jpg) |
| species-meonggae.jpg | Totti | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Halocynthia_roretzi_Uminomori.jpg) |
| species-gunso.jpg | Izuzuki Diver | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Aplysia_kurodai.jpg) |
| species-miyeok.jpg | CSIRO | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:CSIRO_ScienceImage_952_Undaria_pinnatifida_Japanese_kelp.jpg) |
| place-myodo.jpg | Steve46814 | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Yi_Sun-sin_Bridge_18-04174.jpg) |
| species-flyingsquid.jpg | Almandine | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Todarodes_pacificus.jpg) |
| species-barredknifejaw.jpg | Nicola Crockford | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Oplegnathus_fasciatus_454966244_(centered).jpg) |
| place-beomseom.jpg | Alex Brown | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Beomseom_Island.jpg) |
| place-ulleungdo.jpg | KOCIS/Korea.net | CC BY-SA 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:KOCIS_Ulleungdo,_or_Ulleung_Island_(4925987614).jpg) |
| place-oryukdo.jpg | Choi2451 | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Oryukdo_Skywalk_in_Busan,_South_Korea.jpg) |
| place-yeongheungdo.jpg | Jpbarrass | Public Domain | [Commons](https://commons.wikimedia.org/wiki/File:2010-09-23_-_Simripo_Beach,_Yeongheung_Island.jpg) |
| place-jebudo.jpg | Moonhayun | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:The_Jebu_Beach.jpg) |
| place-muuido.jpg | Ken Eckert | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Cabana_at_Hanagae_Beach,_Muuido.jpg) |
| place-geomundo.jpg | Gupdaal | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Geomundo_and_Baekdo_from_Bultanbong.jpg) |
| place-janghohang.jpg | 우한길(HK Woo) | CC BY 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:%ED%95%9C%EA%B5%AD%EC%9D%98_%EB%82%98%ED%8F%B4%EB%A6%AC_%EC%9E%A5%ED%98%B8_-_panoramio.jpg) |
| gear-hooks.jpg | daniel jaeger | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Fishing_hooks_on_white_surface.jpg) |
| gear-hooks2.jpg | Wikimedia Commons(작가 미기재) | 공개 도메인 | [Commons](https://commons.wikimedia.org/wiki/File:FishHooks.JPG) |
| gear-swivel2.jpg | Raboe001 | CC BY-SA 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Angeln_zubehoer_wirbel_02.jpg) |
| gear-splitshot.jpg | Mx. Granger | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Split_shot_1.jpg) |
| gear-floats.jpg | Tomomarusan | CC BY 2.5 | [Commons](https://commons.wikimedia.org/wiki/File:Floaters(fishing).JPG) |
| gear-floats2.jpg | User:JrawX | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Fishing_floats.png) |
| gear-chemi.jpg | Snow64 | 공개 도메인 | [Commons](https://commons.wikimedia.org/wiki/File:Chemical-light01.jpg) |
| gear-line.jpg | George Chernilevsky | CC BY 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Fishing_lines_2025_G1.jpg) |
| gear-spinning.jpg | JaredMcKenzie | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:A_3000_sized_spinning_reel.jpg) |
| gear-baitcast.jpg | Petey21 | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Abu_Garcia_Ambassadeur_baitcasting_reel.jpg) |
| gear-guides.jpg | Drakedm09 | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Fujiguides.jpg) |
| safety-lifevest.jpg | Daderot | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Life_vests_-_Arlington,_MA.jpg) |
| safety-tetrapod.jpg | そらみみ (Soramimi) | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Coast_and_tetrapods_from_breakwater_of_Chatan_Sunset_Beach.JPG) |
| safety-pier.jpg | NevinThompson | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Concrete_pier_on_Tsuruga_Bay_with_anglers,_May_2016.jpg) |
| safety-coastguard.jpg | 95016maphack | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Korea_Coast_Guard_1005.jpg) |
| handling-ice.jpg | Daderot | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Fish_on_ice_-_Massachusetts_-_01.jpg) |
| handling-thermometer.jpg | Tony Webster | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Rubbermaid_R80DC_Refrigerator_Freezer_Thermometer_(40251799920).jpg) |
| handling-hoe.jpg | ebifry | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:Korean.food-Hoe-02.jpg) |
| tidalflat-fiddlercrab.jpg | lumoplank | CC0 | [Commons](https://commons.wikimedia.org/wiki/File:Suncheon_Bay_Natural_Reserve_-_SuncheonBNG2975.jpg) |
| tidalflat-mudskipper.jpg | Pekachu | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Mutsugoro_pair_Higashiyoka_coast.JPG) |
| diving-buoy.jpg | Calcineur | CC BY-SA 3.0 | [Commons](https://commons.wikimedia.org/wiki/File:Bou%C3%A9e_de_chasse_sous_marine.jpg) |

일부 사진은 한국에서 촬영된 정확히 같은 활동/종의 사진을 Commons에서 찾지 못해, 같은 종·근연종의 해외 사진으로 대체했습니다(페이지 캡션에 "근연종"·"해외 사례"로 표시).

원본보다 웹 로딩 속도를 위해 리사이즈·압축했습니다(가로 최대 1400px, 품질 82%).

## 지도·데이터 출처 (낚시 통제·금지구역 지도)

- 지도 타일: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL)
- 지도 라이브러리: [Leaflet](https://leafletjs.com/) 1.9.4 (BSD-2-Clause), cdnjs에서 불러오며 SRI 해시로 검증
- 구역 정보: 공공데이터포털에 지자체가 올린 자료(아산시·고성군·화순군·밀양시·당진시, 이용허락범위 제한 없음)와 해양경찰서 출입통제 관련 보도·행정예고
- 좌표: 아산시는 자료에 적힌 좌표, 나머지는 위키백과 좌표(CC BY-SA 4.0) 또는 OpenStreetMap 지명 좌표(대략 위치)
- 지도에 없는 곳이 낚시 가능하다는 뜻이 아니며, 구역 경계가 아닌 대략 위치입니다.
