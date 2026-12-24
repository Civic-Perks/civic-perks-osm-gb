# United Kingdom — OpenStreetMap places and cities

The named places and the cities of **United Kingdom** (GB), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,403,728 places in 258 part(s) of this repository
- 111,805 cities, towns, villages and hamlets in 9 file(s) under `cities/`
- 340,241 transport stops and 15,331 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **77 cities**, **1,612 towns** and 110,116 smaller settlements, 111,805 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aberdeen | city | 57.1482 | -2.0928 |
| Armagh | city | 54.3482 | -6.6540 |
| Bangor | city | 53.2277 | -4.1269 |
| Bangor | city | 54.6626 | -5.6679 |
| Bath | city | 51.3814 | -2.3597 |
| Belfast | city | 54.5964 | -5.9302 |
| Birmingham | city | 52.4797 | -1.9027 |
| Bradford | city | 53.7944 | -1.7519 |
| Brighton | city | 50.8215 | -0.1401 |
| Bristol | city | 51.4538 | -2.5973 |
| Cambridge | city | 52.2055 | 0.1187 |
| Canterbury | city | 51.2800 | 1.0802 |
| Cardiff | city | 51.4817 | -3.1792 |
| Carlisle | city | 54.8948 | -2.9362 |
| Chelmsford | city | 51.7345 | 0.4731 |
| Chester | city | 53.1909 | -2.8909 |
| Chichester | city | 50.8365 | -0.7792 |
| City of London | city | 51.5156 | -0.0920 |
| City of Westminster | city | 51.4973 | -0.1371 |
| Colchester | city | 51.8897 | 0.8995 |
| Coventry | city | 52.4082 | -1.5105 |
| Derby | city | 52.9233 | -1.4766 |
| Derry/Londonderry | city | 54.9979 | -7.3213 |
| Doncaster | city | 53.5228 | -1.1335 |
| Dundee | city | 56.4606 | -2.9702 |
| Dunfermline | city | 56.0714 | -3.4616 |
| Durham | city | 54.7770 | -1.5756 |
| Edinburgh | city | 55.9534 | -3.1884 |
| Ely | city | 52.3990 | 0.2633 |
| Exeter | city | 50.7256 | -3.5269 |
| Glasgow | city | 55.8612 | -4.2502 |
| Gloucester | city | 51.8654 | -2.2458 |
| Hereford | city | 52.0554 | -2.7152 |
| Hull | city | 53.7436 | -0.3395 |
| Inverness | city | 57.4790 | -4.2257 |
| Lancaster | city | 54.0488 | -2.8013 |
| Leeds | city | 53.7974 | -1.5438 |
| Leicester | city | 52.6362 | -1.1332 |
| Lichfield | city | 52.6844 | -1.8275 |
| Lincoln | city | 53.2293 | -0.5405 |
| Lisburn | city | 54.5113 | -6.0467 |
| Liverpool | city | 53.4072 | -2.9917 |
| London | city | 51.5074 | -0.1278 |
| Manchester | city | 53.4795 | -2.2451 |
| Milton Keynes | city | 52.0406 | -0.7594 |
| Newcastle upon Tyne | city | 54.9738 | -1.6132 |
| Newport | city | 51.5860 | -2.9939 |
| Newry | city | 54.1775 | -6.3375 |
| Norwich | city | 52.6286 | 1.2924 |
| Nottingham | city | 52.9534 | -1.1497 |
| Oxford | city | 51.7520 | -1.2578 |
| Perth | city | 56.3959 | -3.4303 |
| Peterborough | city | 52.5726 | -0.2427 |
| Plymouth | city | 50.3714 | -4.1425 |
| Portsmouth | city | 50.8000 | -1.0906 |
| Preston | city | 53.7593 | -2.6993 |
| Ripon | city | 54.1362 | -1.5238 |
| Salford | city | 53.4877 | -2.2892 |
| Salisbury | city | 51.0691 | -1.7954 |
| Sheffield | city | 53.3807 | -1.4702 |
| Southampton | city | 50.9025 | -1.4042 |
| Southend-on-Sea | city | 51.5388 | 0.7128 |
| St Albans | city | 51.7531 | -0.3380 |
| St Asaph | city | 53.2576 | -3.4439 |
| St Davids | city | 51.8811 | -5.2659 |
| Stirling | city | 56.1181 | -3.9360 |
| Stoke-on-Trent | city | 53.0162 | -2.1813 |
| Sunderland | city | 54.9059 | -1.3829 |
| Swansea | city | 51.6196 | -3.9459 |
| Truro | city | 50.2633 | -5.0518 |
| Wakefield | city | 53.6829 | -1.4967 |
| Wells | city | 51.2094 | -2.6451 |
| Winchester | city | 51.0613 | -1.3132 |
| Wolverhampton | city | 52.5848 | -2.1276 |
| Worcester | city | 52.1912 | -2.2207 |
| Wrexham | city | 53.0465 | -2.9938 |
| York | city | 53.9591 | -1.0815 |
| Aberaeron | town | 52.2432 | -4.2600 |
| Abercynon | town | 51.6449 | -3.3284 |
| Aberdare | town | 51.7133 | -3.4456 |
| Aberfeldy | town | 56.6193 | -3.8651 |
| Abergavenny | town | 51.8213 | -3.0148 |
| Abergele | town | 53.2841 | -3.5811 |
| Abersychan | town | 51.7284 | -3.0595 |
| Abertillery | town | 51.7300 | -3.1360 |
| Aberystwyth | town | 52.4143 | -4.0817 |
| Abingdon | town | 51.6715 | -1.2780 |
| Aboyne | town | 57.0766 | -2.7792 |
| Accrington | town | 53.7541 | -2.3655 |
| Acle | town | 52.6385 | 1.5491 |
| Acle | town | 52.6392 | 1.5481 |
| Acton | town | 51.5081 | -0.2733 |
| Addlestone | town | 51.3711 | -0.4896 |
| Airdrie | town | 55.8661 | -3.9805 |
| Alcester | town | 52.2150 | -1.8696 |
| Aldeburgh | town | 52.1524 | 1.6016 |
| Aldershot | town | 51.2494 | -0.7630 |
| Aldridge | town | 52.6044 | -1.9175 |
| Alexandria | town | 55.9879 | -4.5822 |
| Alford | town | 53.2591 | 0.1777 |
| Alford | town | 57.2319 | -2.7016 |
| Alfreton | town | 53.0973 | -1.3900 |
| Alloa | town | 56.1156 | -3.7922 |
| Alloway | town | 55.4330 | -4.6330 |
| Alness | town | 57.6959 | -4.2542 |
| Alnwick | town | 55.4133 | -1.7072 |
| Alsager | town | 53.0961 | -2.3046 |
| Alston | town | 54.8125 | -2.4410 |
| Alton | town | 51.1489 | -0.9758 |
| Altrincham | town | 53.3840 | -2.3525 |
| Alva | town | 56.1530 | -3.8011 |
| Alyth | town | 56.6225 | -3.2303 |
| Amble | town | 55.3338 | -1.5839 |
| Ambleside | town | 54.4320 | -2.9630 |
| Amersham | town | 51.6767 | -0.6077 |
| Amesbury | town | 51.1723 | -1.7817 |
| Amlwch | town | 53.4090 | -4.3426 |
| Ammanford | town | 51.7926 | -3.9888 |
| Ampthill | town | 52.0319 | -0.4929 |
| Andover | town | 51.2078 | -1.4793 |
| Annan | town | 54.9873 | -3.2620 |
| Anstruther | town | 56.2228 | -2.7005 |
| Antrim | town | 54.7151 | -6.2192 |
| Appleby-in-Westmorland | town | 54.5772 | -2.4909 |
| Arbroath | town | 56.5587 | -2.5816 |
| Ardrossan | town | 55.6401 | -4.8149 |
| Arlesey | town | 52.0071 | -0.2655 |
| Arlesey | town | 52.0156 | -0.2633 |
| Armadale | town | 55.8988 | -3.7002 |
| Arnold | town | 53.0053 | -1.1256 |
| Arundel | town | 50.8541 | -0.5534 |
| Ascot | town | 51.4101 | -0.6680 |
| Ashbourne | town | 53.0173 | -1.7343 |
| Ashburton | town | 50.5156 | -3.7563 |
| Ashby de la Zouch | town | 52.7471 | -1.4712 |
| Ashford | town | 51.1486 | 0.8723 |
| Ashford | town | 51.4330 | -0.4620 |
| Ashington | town | 55.1832 | -1.5703 |
| Ashtead | town | 51.3055 | -0.3072 |
| Ashton-in-Makerfield | town | 53.4852 | -2.6418 |
| Ashton-under-Lyne | town | 53.4865 | -2.0987 |
| Askam-in-Furness | town | 54.1887 | -3.2039 |
| Askern | town | 53.6168 | -1.1532 |
| Aspatria | town | 54.7642 | -3.3286 |
| Astley | town | 53.5010 | -2.4497 |
| Atherstone | town | 52.5772 | -1.5434 |
| Atherton | town | 53.5250 | -2.4906 |
| Attleborough | town | 52.5180 | 1.0106 |
| Auchterarder | town | 56.2963 | -3.7066 |
| Auchtermuchty | town | 56.2921 | -3.2328 |
| Audenshaw | town | 53.4705 | -2.1240 |
| Aviemore | town | 57.1938 | -3.8289 |
| Axbridge | town | 51.2871 | -2.8173 |
| Axminster | town | 50.7821 | -2.9980 |
| Aylesbury | town | 51.8161 | -0.8130 |
| Aylsham | town | 52.7950 | 1.2512 |
| Ayr | town | 55.4628 | -4.6303 |
| Bacup | town | 53.7025 | -2.2010 |
| Bagillt | town | 53.2641 | -3.1676 |
| Baildon | town | 53.8526 | -1.7657 |
| Bakewell | town | 53.2148 | -1.6759 |
| Baldock | town | 51.9890 | -0.1882 |
| Balerno | town | 55.8839 | -3.3388 |
| Ballater | town | 57.0495 | -3.0405 |
| Ballingry | town | 56.1648 | -3.3253 |
| Balloch | town | 56.0040 | -4.5789 |
| Ballycastle | town | 55.2007 | -6.2503 |
| Ballyclare | town | 54.7525 | -6.0011 |
| Ballymena | town | 54.8663 | -6.2760 |
| Ballymoney | town | 55.0703 | -6.5173 |
| Ballynahinch | town | 54.4026 | -5.8960 |
| Bampton | town | 50.9908 | -3.4865 |
| Banbridge | town | 54.3514 | -6.2715 |
| Banbury | town | 52.0602 | -1.3403 |
| Banchory | town | 57.0514 | -2.5045 |
| Banff | town | 57.6645 | -2.5217 |
| Bannockburn | town | 56.0909 | -3.9132 |
| Banstead | town | 51.3239 | -0.1987 |
| Bargoed | town | 51.6911 | -3.2290 |
| Barking | town | 51.5390 | 0.0804 |
| Barmouth | town | 52.7210 | -4.0536 |
| Barnard Castle | town | 54.5448 | -1.9246 |
| Barnes | town | 51.4737 | -0.2493 |
| Barnoldswick | town | 53.9171 | -2.1873 |
| Barnsley | town | 53.5528 | -1.4828 |
| Barnstaple | town | 51.0804 | -4.0601 |
| Barrhead | town | 55.8011 | -4.3900 |
| Barrow-in-Furness | town | 54.1113 | -3.2290 |
| Barry | town | 51.4065 | -3.2667 |
| Barton-upon-Humber | town | 53.6858 | -0.4395 |
| Basildon | town | 51.5702 | 0.4584 |
| Basingstoke | town | 51.2626 | -1.1010 |
| Basingstoke | town | 51.2628 | -1.0862 |
| Bathgate | town | 55.9009 | -3.6415 |
| Batley | town | 53.7166 | -1.6364 |
| Battle | town | 50.9173 | 0.4839 |
| Bawtry | town | 53.4312 | -1.0207 |
| Beaconsfield | town | 51.6083 | -0.6571 |
| Beaminster | town | 50.8090 | -2.7392 |
| Bearsden | town | 55.9205 | -4.3332 |
| Beauly | town | 57.4836 | -4.4598 |
| Beaumaris | town | 53.2630 | -4.0921 |
| Bebington | town | 53.3504 | -3.0056 |
| Beccles | town | 52.4584 | 1.5623 |
| Bedale | town | 54.2882 | -1.5915 |
| Bedford | town | 52.1364 | -0.4675 |
| Bedlington | town | 55.1324 | -1.5981 |
| Bedworth | town | 52.4793 | -1.4663 |
| Beeston | town | 52.9257 | -1.2162 |
| Beith | town | 55.7507 | -4.6328 |
| Bellshill | town | 55.8189 | -4.0226 |
| Belper | town | 53.0229 | -1.4817 |
| Benfleet | town | 51.5674 | 0.5513 |
| Berkeley | town | 51.6914 | -2.4585 |
| Berkhamsted | town | 51.7607 | -0.5653 |
| Berwick-upon-Tweed | town | 55.7692 | -2.0027 |
| Bethesda | town | 53.1809 | -4.0614 |
| Beverley | town | 53.8426 | -0.4316 |
| Bewdley | town | 52.3755 | -2.3162 |
| Bexhill-on-Sea | town | 50.8420 | 0.4709 |
| Bexleyheath | town | 51.4565 | 0.1461 |
| Bicester | town | 51.8988 | -1.1519 |
| Biddulph | town | 53.1165 | -2.1731 |
| Bideford | town | 51.0181 | -4.2064 |
| Biggar | town | 55.6245 | -3.5216 |
| Biggin Hill | town | 51.3166 | 0.0327 |
| Biggleswade | town | 52.0882 | -0.2589 |
| Billericay | town | 51.6245 | 0.4168 |
| Billingham | town | 54.6073 | -1.2911 |
| Billingshurst | town | 51.0229 | -0.4516 |
| Bilston | town | 52.5700 | -2.0822 |
| Bingham | town | 52.9516 | -0.9522 |
| Bingley | town | 53.8479 | -1.8384 |
| Birchington | town | 51.3739 | 1.3071 |
| Birkenhead | town | 53.3895 | -3.0248 |
| Birstall | town | 53.7320 | -1.6603 |
| Birtley | town | 54.8986 | -1.5796 |
| Bishop Auckland | town | 54.6641 | -1.6753 |
| Bishop's Castle | town | 52.4936 | -2.9979 |
| Bishop's Cleeve | town | 51.9468 | -2.0565 |
| Bishop's Stortford | town | 51.8676 | 0.1632 |
| Bishop's Waltham | town | 50.9549 | -1.2140 |
| Bishopbriggs | town | 55.9044 | -4.2249 |
| Bishopton | town | 55.9101 | -4.5101 |
| Blackburn | town | 53.7493 | -2.4841 |
| Blackburn | town | 55.8713 | -3.6227 |
| Blackheath | town | 52.4756 | -2.0387 |
| Blackpool | town | 53.8179 | -3.0510 |
| Blackwater | town | 51.3306 | -0.7788 |
| Blackwood | town | 51.6663 | -3.1974 |
| Blaenau Ffestiniog | town | 52.9957 | -3.9363 |
| Blaenavon | town | 51.7728 | -3.0844 |
| Blaina | town | 51.7645 | -3.1603 |
| Blairgowrie and Rattray | town | 56.5927 | -3.3389 |
| Blandford Forum | town | 50.8560 | -2.1652 |
| Blantyre | town | 55.7935 | -4.0923 |
| Blaydon on Tyne | town | 54.9646 | -1.7115 |
| Bletchley | town | 51.9944 | -0.7326 |
| Bloxwich | town | 52.6161 | -2.0030 |
| Blyth | town | 55.1271 | -1.5100 |
| Bo'ness | town | 56.0098 | -3.6074 |
| Bo'ness | town | 56.0177 | -3.6074 |
| Bodmin | town | 50.4707 | -4.7243 |
| Bognor Regis | town | 50.7835 | -0.6731 |
| Bollington | town | 53.2935 | -2.1108 |
| Bolsover | town | 53.2287 | -1.2913 |
| Bolton | town | 53.5783 | -2.4300 |
| Bonhill | town | 55.9816 | -4.5733 |
| Bonnybridge | town | 56.0014 | -3.8877 |
| Bonnyrigg | town | 55.8751 | -3.1059 |
| Bootle | town | 53.4507 | -2.9949 |
| Bordon | town | 51.1091 | -0.8593 |
| Borehamwood | town | 51.6555 | -0.2764 |
| Boroughbridge | town | 54.0943 | -1.3947 |
| Borth | town | 52.4881 | -4.0508 |
| Boston | town | 52.9777 | -0.0238 |
| Bothwell | town | 55.8027 | -4.0677 |
| Bourne | town | 52.7682 | -0.3772 |
| Bournemouth | town | 50.7201 | -1.8799 |
| Bovey Tracey | town | 50.5924 | -3.6761 |
| Bowmore | town | 55.7574 | -6.2883 |
| Bowness on Windermere | town | 54.3647 | -2.9196 |
| Bracebridge | town | 53.2020 | -0.5552 |
| Brackley | town | 52.0279 | -1.1485 |
| Bracknell | town | 51.4166 | -0.7494 |
| Bradford on Avon | town | 51.3467 | -2.2504 |
| Brading | town | 50.6812 | -1.1422 |
| Bradley Stoke | town | 51.5357 | -2.5493 |
| Bradninch | town | 50.8265 | -3.4237 |
| Braintree | town | 51.8780 | 0.5536 |
| Bramhall | town | 53.3686 | -2.1594 |
| Brampton | town | 54.9422 | -2.7344 |
| Brandon | town | 52.4482 | 0.6241 |
| Brechin | town | 56.7315 | -2.6600 |
| Brecon | town | 51.9472 | -3.3917 |
| Brentford | town | 51.4864 | -0.3217 |
| Brentwood | town | 51.6202 | 0.3019 |
| Bridge of Allan | town | 56.1550 | -3.9481 |
| Bridge of Earn | town | 56.3491 | -3.4065 |
| Bridgend | town | 51.5050 | -3.5757 |
| Bridgnorth | town | 52.5346 | -2.4194 |
| Bridgwater | town | 51.1283 | -3.0037 |
| Bridlington | town | 54.0822 | -0.1909 |
| Bridport | town | 50.7338 | -2.7589 |
| Brierfield | town | 53.8253 | -2.2330 |
| Brierley Hill | town | 52.4823 | -2.1238 |
| Brigg | town | 53.5525 | -0.4896 |
| Brighouse | town | 53.7028 | -1.7801 |
| Brightlingsea | town | 51.8109 | 1.0253 |
| Briton Ferry | town | 51.6360 | -3.8217 |
| Brixham | town | 50.3952 | -3.5145 |
| Broadstairs | town | 51.3587 | 1.4408 |
| Bromborough | town | 53.3334 | -2.9775 |
| Bromley | town | 51.4028 | 0.0148 |
| Bromsgrove | town | 52.3354 | -2.0597 |
| Bromyard | town | 52.1885 | -2.5107 |
| Broseley | town | 52.6134 | -2.4827 |
| Broughton | town | 53.5656 | -0.5539 |
| Broughton in Furness | town | 54.2777 | -3.2114 |
| Brownhills | town | 52.6422 | -1.9272 |
| Broxbourne | town | 51.7466 | -0.0191 |
| Broxburn | town | 55.9344 | -3.4694 |
| Bruton | town | 51.1122 | -2.4533 |
| Brynaman | town | 51.8122 | -3.8677 |
| Brynmawr | town | 51.7982 | -3.1740 |
| Buckfastleigh | town | 50.4813 | -3.7781 |
| Buckhaven | town | 56.1711 | -3.0334 |
| Buckhurst Hill | town | 51.6269 | 0.0415 |
| Buckie | town | 57.6763 | -2.9649 |
| Buckingham | town | 51.9999 | -0.9877 |
| Buckley | town | 53.1702 | -3.0800 |
| Bude | town | 50.8285 | -4.5469 |
| Budleigh Salterton | town | 50.6296 | -3.3272 |
| Builth Wells | town | 52.1493 | -3.4058 |
| Bulwell | town | 53.0011 | -1.1972 |
| Bungay | town | 52.4562 | 1.4373 |
| Buntingford | town | 51.9467 | -0.0173 |
| Burford | town | 51.8082 | -1.6358 |
| Burgess Hill | town | 50.9575 | -0.1333 |
| Burgh Le Marsh | town | 53.1620 | 0.2438 |
| Burnham-on-Crouch | town | 51.6253 | 0.8177 |
| Burnham-on-Sea | town | 51.2377 | -2.9987 |
| Burnley | town | 53.7907 | -2.2439 |
| Burntisland | town | 56.0594 | -3.2331 |
| Burntwood | town | 52.6792 | -1.9155 |
| Burry Port | town | 51.6858 | -4.2502 |
| Burscough | town | 53.5934 | -2.8501 |
| Burslem | town | 53.0451 | -2.1961 |
| Burton Latimer | town | 52.3639 | -0.6777 |
| Burton upon Trent | town | 52.8027 | -1.6299 |
| Bury | town | 53.5928 | -2.2973 |
| Bury St Edmunds | town | 52.2460 | 0.7125 |
| Bushey | town | 51.6442 | -0.3622 |
| Buxton | town | 53.2593 | -1.9101 |
| Caernarfon | town | 53.1394 | -4.2770 |
| Caerphilly | town | 51.5745 | -3.2208 |
| Cainscross | town | 51.7431 | -2.2408 |
| Caister on Sea | town | 52.6508 | 1.7238 |
| Caistor | town | 53.4969 | -0.3154 |
| Caldicot | town | 51.5913 | -2.7518 |
| Callander | town | 56.2414 | -4.2098 |
| Callander | town | 56.2437 | -4.2148 |
| Callington | town | 50.5026 | -4.3134 |
| Calne | town | 51.4380 | -2.0051 |
| Camberley | town | 51.3393 | -0.7461 |
| Camborne | town | 50.2139 | -5.2990 |
| Cambourne | town | 52.2179 | -0.0666 |
| Cambourne | town | 52.2200 | -0.0701 |
| Cambuslang | town | 55.8192 | -4.1686 |
| Camden Town | town | 51.5393 | -0.1428 |
| Camelford | town | 50.6210 | -4.6803 |
| Campbeltown | town | 55.4242 | -5.6051 |
| Cannock | town | 52.6882 | -2.0324 |
| Canvey Island | town | 51.5219 | 0.5925 |
| Cape Hill | town | 52.4868 | -1.9605 |
| Cardenden | town | 56.1465 | -3.2622 |
| Cardigan | town | 52.0840 | -4.6604 |
| Carlton | town | 52.9669 | -1.0879 |
| Carluke | town | 55.7343 | -3.8382 |
| Carmarthen | town | 51.8591 | -4.3116 |
| Carnforth | town | 54.1282 | -2.7701 |
| Carnoustie | town | 56.5010 | -2.7114 |
| Carrickfergus | town | 54.7136 | -5.8073 |
| Carryduff | town | 54.5185 | -5.8875 |
| Carshalton | town | 51.3658 | -0.1611 |
| Carterton | town | 51.7592 | -1.5944 |
| Castle Cary | town | 51.0888 | -2.5148 |
| Castle Donington | town | 52.8412 | -1.3410 |
| Castle Douglas | town | 54.9401 | -3.9305 |
| Castlederg | town | 54.7088 | -7.5931 |
| Castleford | town | 53.7262 | -1.3517 |
| Castlewellan | town | 54.2574 | -5.9435 |
| Caterham | town | 51.2822 | -0.0772 |
| Catford | town | 51.4453 | -0.0198 |
| Catterick Garrison | town | 54.3735 | -1.7208 |
| Chadderton | town | 53.5455 | -2.1378 |
| Chagford | town | 50.6731 | -3.8402 |
| Chandler's Ford | town | 50.9828 | -1.3833 |
| Chapel St Leonards | town | 53.2254 | 0.3378 |
| Chapel-en-le-Frith | town | 53.3233 | -1.9148 |
| Chapelhall | town | 55.8445 | -3.9483 |
| Chard | town | 50.8737 | -2.9597 |
| Charlbury | town | 51.8727 | -1.4824 |
| Chatham | town | 51.3819 | 0.5266 |
| Chatteris | town | 52.4549 | 0.0504 |
| Cheadle | town | 52.9867 | -1.9899 |
| Cheadle | town | 53.3936 | -2.2122 |
| Cheadle Hulme | town | 53.3710 | -2.1928 |
| Chelmsley Wood | town | 52.4799 | -1.7392 |
| Cheltenham | town | 51.8996 | -2.0712 |
| Chepstow | town | 51.6409 | -2.6767 |
| Chertsey | town | 51.3923 | -0.5038 |
| Chesham | town | 51.7063 | -0.6123 |
| Cheshunt | town | 51.7020 | -0.0336 |
| Chester-le-Street | town | 54.8543 | -1.5750 |
| Chesterfield | town | 53.2352 | -1.4264 |
| Chickerell | town | 50.6245 | -2.5036 |
| Chigwell | town | 51.6228 | 0.0805 |
| Chippenham | town | 51.4588 | -2.1159 |
| Chipping Barnet | town | 51.6531 | -0.2002 |
| Chipping Campden | town | 52.0497 | -1.7814 |
| Chipping Norton | town | 51.9418 | -1.5455 |
| Chipping Ongar | town | 51.7060 | 0.2453 |
| Chipping Sodbury | town | 51.5382 | -2.3927 |
| Chirk | town | 52.9320 | -3.0564 |
| Chiswick | town | 51.4923 | -0.2638 |
| Chorley | town | 53.6532 | -2.6294 |
| Christchurch | town | 50.7349 | -1.7779 |
| Chudleigh | town | 50.6046 | -3.6005 |
| Chulmleigh | town | 50.9127 | -3.8690 |
| Church Stretton | town | 52.5391 | -2.8078 |
| Cinderford | town | 51.8245 | -2.4985 |
| Cirencester | town | 51.7171 | -1.9662 |
| Clackmannan | town | 56.1074 | -3.7525 |
| Clacton-on-Sea | town | 51.7884 | 1.1528 |
| Clare | town | 52.0793 | 0.5821 |
| Clarkston | town | 55.7893 | -4.2762 |
| Clay Cross | town | 53.1653 | -1.4132 |
| Clayton-le-Moors | town | 53.7734 | -2.3893 |
| Cleator Moor | town | 54.5219 | -3.5175 |
| Cleckheaton | town | 53.7253 | -1.7127 |
| Cleethorpes | town | 53.5572 | -0.0290 |
| Cleobury Mortimer | town | 52.3790 | -2.4813 |
| Clevedon | town | 51.4361 | -2.8527 |
| Cleveleys | town | 53.8782 | -3.0429 |
| Clitheroe | town | 53.8717 | -2.3927 |
| Clowne | town | 53.2761 | -1.2623 |
| Clun | town | 52.4212 | -3.0301 |
| Clydach | town | 51.6964 | -3.8916 |
| Clydebank | town | 55.9030 | -4.4040 |
| Coalisland | town | 54.5395 | -6.7005 |
| Coalville | town | 52.7258 | -1.3741 |
| Coatbridge | town | 55.8625 | -4.0260 |
| Cobham | town | 51.3300 | -0.4121 |
| Cockenzie and Port Seton | town | 55.9706 | -2.9577 |
| Cockermouth | town | 54.6636 | -3.3658 |
| Coggeshall | town | 51.8755 | 0.6864 |
| Colburn | town | 54.3794 | -1.6858 |
| Coldstream | town | 55.6512 | -2.2530 |
| Coleford | town | 51.7941 | -2.6173 |
| Coleraine | town | 55.1316 | -6.6719 |
| Coleshill | town | 52.4986 | -1.7067 |
| Colne | town | 53.8568 | -2.1691 |
| Colwyn Bay | town | 53.2953 | -3.7262 |
| Colyton | town | 50.7406 | -3.0701 |
| Comber | town | 54.5498 | -5.7454 |
| Congleton | town | 53.1635 | -2.2108 |
| Coningsby | town | 53.1056 | -0.1747 |
| Conisbrough | town | 53.4810 | -1.2327 |
| Connah's Quay | town | 53.2199 | -3.0662 |
| Consett | town | 54.8519 | -1.8334 |
| Conwy | town | 53.2812 | -3.8287 |
| Cookstown | town | 54.6437 | -6.7416 |
| Corbridge | town | 54.9740 | -2.0175 |
| Corby | town | 52.4877 | -0.7033 |
| Corsham | town | 51.4321 | -2.1854 |
| Corwen | town | 52.9805 | -3.3732 |
| Coseley | town | 52.5441 | -2.0880 |
| Cotgrave | town | 52.9109 | -1.0375 |
| Coulsdon | town | 51.3200 | -0.1394 |
| Coupar Angus | town | 56.5454 | -3.2674 |
| Cowbridge | town | 51.4617 | -3.4473 |
| Cowdenbeath | town | 56.1111 | -3.3439 |
| Cowes | town | 50.7633 | -1.2985 |
| Cradley Heath | town | 52.4721 | -2.0836 |
| Craigavon | town | 54.4507 | -6.3922 |
| Crail | town | 56.2607 | -2.6267 |
| Cramlington | town | 55.0856 | -1.5907 |
| Cranbrook | town | 50.7521 | -3.3982 |
| Cranbrook | town | 51.0966 | 0.5321 |
| Craven Arms | town | 52.4397 | -2.8356 |
| Crawley | town | 51.1103 | -0.1801 |
| Crediton | town | 50.7896 | -3.6590 |
| Creetown | town | 54.9015 | -4.3792 |
| Crewe | town | 53.0996 | -2.4415 |
| Crewkerne | town | 50.8842 | -2.7952 |
| Criccieth | town | 52.9206 | -4.2332 |
| Crickhowell | town | 51.8591 | -3.1383 |
| Cricklade | town | 51.6412 | -1.8563 |
| Crieff | town | 56.3727 | -3.8397 |
| Cromarty | town | 57.6808 | -4.0347 |
| Cromer | town | 52.9311 | 1.3013 |
| Crook | town | 54.7128 | -1.7517 |
| Crosby | town | 53.4844 | -3.0292 |
| Crossmaglen | town | 54.0772 | -6.6074 |
| Crowborough | town | 51.0590 | 0.1636 |
| Crowland | town | 52.6758 | -0.1683 |
| Crowle | town | 53.6078 | -0.8326 |
| Croydon | town | 51.3737 | -0.1003 |
| Crumlin | town | 54.6206 | -6.2149 |
| Cudworth | town | 53.5734 | -1.4196 |
| Cullen | town | 57.6911 | -2.8196 |
| Cullompton | town | 50.8579 | -3.3928 |
| Cumbernauld | town | 55.9462 | -4.0060 |
| Cumbernauld | town | 55.9478 | -3.9883 |
| Cumnock | town | 55.4541 | -4.2661 |
| Cupar | town | 56.3194 | -3.0116 |
| Cwmbrân | town | 51.6536 | -3.0208 |
| Dalbeattie | town | 54.9307 | -3.8201 |
| Dalgety Bay | town | 56.0371 | -3.3549 |
| Dalkeith | town | 55.8943 | -3.0700 |
| Dalmellington | town | 55.3233 | -4.3970 |
| Dalry | town | 55.7085 | -4.7201 |
| Dalton-in-Furness | town | 54.1564 | -3.1808 |
| Darlaston | town | 52.5733 | -2.0356 |
| Darley Dale | town | 53.1623 | -1.5896 |
| Darlington | town | 54.5242 | -1.5556 |
| Dartford | town | 51.4443 | 0.2181 |
| Dartmouth | town | 50.3515 | -3.5838 |
| Darvel | town | 55.6097 | -4.2818 |
| Darwen | town | 53.6961 | -2.4665 |
| Daventry | town | 52.2579 | -1.1627 |
| Dawley | town | 52.6638 | -2.4652 |
| Dawlish | town | 50.5797 | -3.4689 |
| Deal | town | 51.2240 | 1.4027 |
| Denbigh | town | 53.1854 | -3.4178 |
| Denny | town | 56.0237 | -3.9082 |
| Denton | town | 53.4548 | -2.1153 |
| Dereham | town | 52.6802 | 0.9386 |
| Desborough | town | 52.4418 | -0.8213 |
| Devizes | town | 51.3525 | -1.9958 |
| Dewsbury | town | 53.6909 | -1.6302 |
| Didcot | town | 51.6064 | -1.2460 |
| Dinas Powys | town | 51.4335 | -3.2135 |
| Dingwall | town | 57.5955 | -4.4284 |
| Dinnington | town | 53.3692 | -1.2035 |
| Diss | town | 52.3766 | 1.1137 |
| Diss | town | 52.3769 | 1.1089 |
| Dolgellau | town | 52.7427 | -3.8856 |
| Dollar | town | 56.1628 | -3.6741 |
| Donaghadee | town | 54.6425 | -5.5376 |
| Dorchester | town | 50.7132 | -2.4371 |
| Dorking | town | 51.2325 | -0.3307 |
| Dornoch | town | 57.8797 | -4.0279 |
| Dover | town | 51.1251 | 1.3134 |
| Dovercourt | town | 51.9339 | 1.2777 |
| Downham Market | town | 52.6026 | 0.3773 |
| Downpatrick | town | 54.3279 | -5.7165 |
| Driffield | town | 54.0050 | -0.4391 |
| Droitwich Spa | town | 52.2685 | -2.1486 |
| Dromore | town | 54.4153 | -6.1495 |
| Dronfield | town | 53.3020 | -1.4752 |
| Droylsden | town | 53.4786 | -2.1492 |
| Dudley | town | 52.5111 | -2.0817 |
| Dufftown | town | 57.4449 | -3.1284 |
| Dukinfield | town | 53.4758 | -2.0930 |
| Dulverton | town | 51.0401 | -3.5502 |
| Dumbarton | town | 55.9432 | -4.5709 |
| Dumfries | town | 55.0692 | -3.6107 |
| Dunbar | town | 56.0021 | -2.5158 |
| Dunblane | town | 56.1883 | -3.9641 |
| Dundonald | town | 54.5947 | -5.8105 |
| Dungannon | town | 54.5039 | -6.7704 |
| Dungiven | town | 54.9266 | -6.9237 |
| Dunkeld | town | 56.5656 | -3.5863 |
| Dunoon | town | 55.9481 | -4.9245 |
| Duns | town | 55.7778 | -2.3439 |
| Dunstable | town | 51.8861 | -0.5209 |
| Dursley | town | 51.6814 | -2.3538 |
| Ealing | town | 51.5127 | -0.3052 |
| Earby | town | 53.9160 | -2.1427 |
| Earl Shilton | town | 52.5755 | -1.3161 |
| Earlestown | town | 53.4519 | -2.6425 |
| Easingwold | town | 54.1216 | -1.1928 |
| East Calder | town | 55.8949 | -3.4642 |
| East Cowes | town | 50.7595 | -1.2852 |
| East Finchley | town | 51.5891 | -0.1661 |
| East Grinstead | town | 51.1286 | -0.0143 |
| East Ham | town | 51.5331 | 0.0545 |
| East Kilbride | town | 55.7606 | -4.1777 |
| Eastbourne | town | 50.7664 | 0.2782 |
| Eastleigh | town | 50.9692 | -1.3517 |
| Eastwood | town | 53.0172 | -1.3039 |
| Ebbsfleet Valley | town | 51.4342 | 0.2973 |
| Ebbw Vale | town | 51.7813 | -3.2084 |
| Eccles | town | 53.4841 | -2.3375 |
| Eccleshall | town | 52.8581 | -2.2511 |
| Eckington | town | 53.3090 | -1.3558 |
| Edenbridge | town | 51.1958 | 0.0639 |
| Edgware | town | 51.6176 | -0.2767 |
| Egham | town | 51.4313 | -0.5473 |
| Egremont | town | 54.4822 | -3.5284 |
| Elderslie | town | 55.8368 | -4.4841 |
| Elgin | town | 57.6488 | -3.3148 |
| Elland | town | 53.6856 | -1.8383 |
| Ellesmere | town | 52.9074 | -2.8939 |
| Ellesmere Port | town | 53.2789 | -2.9022 |
| Ellon | town | 57.3650 | -2.0710 |
| Eltham | town | 51.4506 | 0.0541 |
| Emersons Green | town | 51.4928 | -2.4759 |
| Emsworth | town | 50.8473 | -0.9371 |
| Enfield | town | 51.6521 | -0.0810 |
| Enniskillen | town | 54.3448 | -7.6389 |
| Epping | town | 51.6983 | 0.1103 |
| Epsom | town | 51.3326 | -0.2678 |
| Epworth | town | 53.5249 | -0.8202 |
| Erith | town | 51.4808 | 0.1792 |
| Erskine | town | 55.9042 | -4.4492 |
| Esher | town | 51.3694 | -0.3654 |
| Eton | town | 51.4885 | -0.6092 |
| Evesham | town | 52.0940 | -1.9483 |
| Ewell | town | 51.3502 | -0.2512 |
| Exmouth | town | 50.6191 | -3.4147 |
| Eye | town | 52.3226 | 1.1464 |
| Eyemouth | town | 55.8723 | -2.0894 |
| Failsworth | town | 53.5078 | -2.1619 |
| Fairford | town | 51.7079 | -1.7773 |
| Fakenham | town | 52.8299 | 0.8477 |
| Falkirk | town | 55.9992 | -3.7844 |
| Falmouth | town | 50.1552 | -5.0688 |
| Fareham | town | 50.8527 | -1.1783 |
| Faringdon | town | 51.6582 | -1.5837 |
| Farnborough | town | 51.2919 | -0.7540 |
| Farnham | town | 51.2152 | -0.7985 |
| Farnworth | town | 53.5486 | -2.3970 |
| Farsley | town | 53.8144 | -1.6698 |
| Fauldhouse | town | 55.8276 | -3.7072 |
| Faversham | town | 51.3158 | 0.8911 |
| Fazeley | town | 52.6150 | -1.6995 |
| Featherstone | town | 53.6777 | -1.3583 |
| Felixstowe | town | 51.9639 | 1.3515 |
| Felixstowe | town | 51.9691 | 1.3433 |
| Felpham | town | 50.7905 | -0.6541 |
| Fenny Stratford | town | 51.9984 | -0.7160 |
| Fenton | town | 52.9989 | -2.1647 |
| Ferndown | town | 50.8022 | -1.8906 |
| Ferryhill | town | 54.6879 | -1.5510 |
| Filey | town | 54.2097 | -0.2888 |
| Filton | town | 51.5098 | -2.5741 |
| Finedon | town | 52.3391 | -0.6556 |
| Fishguard | town | 51.9938 | -4.9765 |
| Fleet | town | 51.2810 | -0.8418 |
| Fleetwood | town | 53.9246 | -3.0076 |
| Flint | town | 53.2493 | -3.1345 |
| Flitwick | town | 52.0043 | -0.4937 |
| Folkestone | town | 51.0791 | 1.1794 |
| Foots Cray | town | 51.4187 | 0.1180 |
| Fordingbridge | town | 50.9268 | -1.7917 |
| Fordwich | town | 51.2954 | 1.1256 |
| Forfar | town | 56.6443 | -2.8882 |
| Formby | town | 53.5563 | -3.0657 |
| Forres | town | 57.6099 | -3.6132 |
| Fort William | town | 56.8178 | -5.1109 |
| Fortrose | town | 57.5818 | -4.1305 |
| Fowey | town | 50.3358 | -4.6366 |
| Framlingham | town | 52.2221 | 1.3416 |
| Fraserburgh | town | 57.6936 | -2.0051 |
| Frimley | town | 51.3140 | -0.7441 |
| Frinton-on-Sea | town | 51.8293 | 1.2462 |
| Frodsham | town | 53.2964 | -2.7115 |
| Frome | town | 51.2310 | -2.3217 |
| Gainsborough | town | 53.3995 | -0.7759 |
| Galashiels | town | 55.6157 | -2.8062 |
| Galston | town | 55.6004 | -4.3797 |
| Garforth | town | 53.7905 | -1.3925 |
| Garstang | town | 53.9016 | -2.7735 |
| Gartcosh | town | 55.8888 | -4.0826 |
| Gateshead | town | 54.9626 | -1.6019 |
| Gelli | town | 51.6441 | -3.4766 |
| Gelligaer | town | 51.6640 | -3.2507 |
| Gerrards Cross | town | 51.5878 | -0.5537 |
| Giffnock | town | 55.8048 | -4.2947 |
| Gillingham | town | 51.0385 | -2.2767 |
| Gillingham | town | 51.3872 | 0.5462 |
| Girvan | town | 55.2413 | -4.8554 |
| Glastonbury | town | 51.1480 | -2.7166 |
| Glenrothes | town | 56.1962 | -3.1716 |
| Glossop | town | 53.4434 | -1.9499 |
| Glynneath | town | 51.7484 | -3.6169 |
| Godalming | town | 51.1856 | -0.6127 |
| Godmanchester | town | 52.3196 | -0.1747 |
| Golborne | town | 53.4756 | -2.5994 |
| Gomersal | town | 53.7351 | -1.6871 |
| Goole | town | 53.7036 | -0.8716 |
| Gorebridge | town | 55.8436 | -3.0478 |
| Gorleston-on-Sea | town | 52.5779 | 1.7273 |
| Gorseinon | town | 51.6694 | -4.0416 |
| Gosport | town | 50.7952 | -1.1211 |
| Gourock | town | 55.9620 | -4.8179 |
| Grange-over-Sands | town | 54.1931 | -2.9095 |
| Grangemouth | town | 56.0189 | -3.7230 |
| Grantham | town | 52.9132 | -0.6439 |
| Grantown-on-Spey | town | 57.3295 | -3.6104 |
| Grassington | town | 54.0722 | -1.9975 |
| Gravesend | town | 51.4425 | 0.3695 |
| Grays | town | 51.4781 | 0.3233 |
| Great Dunmow | town | 51.8728 | 0.3624 |
| Great Harwood | town | 53.7867 | -2.4068 |
| Great Missenden | town | 51.7047 | -0.7087 |
| Great Torrington | town | 50.9520 | -4.1429 |
| Great Yarmouth | town | 52.6072 | 1.7315 |
| Greenock | town | 55.9473 | -4.7565 |
| Greenwich | town | 51.4821 | -0.0045 |
| Gretna | town | 54.9953 | -3.0669 |
| Grimsby | town | 53.5671 | -0.0788 |
| Grove Park | town | 51.4319 | 0.0212 |
| Guildford | town | 51.2356 | -0.5732 |
| Guisborough | town | 54.5360 | -1.0511 |
| Guiseley | town | 53.8748 | -1.7075 |
| Haddington | town | 55.9556 | -2.7793 |
| Hadfield | town | 53.4644 | -1.9702 |
| Hadleigh | town | 51.5539 | 0.6087 |
| Hadleigh | town | 52.0442 | 0.9542 |
| Hagley | town | 52.4230 | -2.1417 |
| Hailsham | town | 50.8648 | 0.2579 |
| Halesowen | town | 52.4492 | -2.0515 |
| Halesworth | town | 52.3418 | 1.5002 |
| Halewood | town | 53.3602 | -2.8303 |
| Halifax | town | 53.7229 | -1.8605 |
| Halstead | town | 51.9439 | 0.6382 |
| Haltwhistle | town | 54.9705 | -2.4582 |
| Hamilton | town | 55.7759 | -4.0334 |
| Hampstead | town | 51.5565 | -0.1783 |
| Hanley | town | 53.0261 | -2.1755 |
| Harlech | town | 52.8588 | -4.1075 |
| Harleston | town | 52.4018 | 1.2991 |
| Harlow | town | 51.7686 | 0.0949 |
| Harpenden | town | 51.8145 | -0.3549 |
| Harrogate | town | 53.9922 | -1.5391 |
| Harrow | town | 51.5811 | -0.3375 |
| Hartlepool | town | 54.6857 | -1.2094 |
| Harwich | town | 51.9446 | 1.2898 |
| Harworth | town | 53.4175 | -1.0761 |
| Haslemere | town | 51.0876 | -0.7098 |
| Haslingden | town | 53.7050 | -2.3257 |
| Hastings | town | 50.8551 | 0.5822 |
| Hatfield | town | 51.7635 | -0.2259 |
| Hatfield | town | 53.5746 | -1.0052 |
| Hatherleigh | town | 50.8201 | -4.0724 |
| Havant | town | 50.8519 | -0.9821 |
| Haverfordwest | town | 51.8021 | -4.9684 |
| Haverhill | town | 52.0833 | 0.4354 |
| Hawes | town | 54.3041 | -2.1965 |
| Hawick | town | 55.4226 | -2.7867 |
| Haxby | town | 54.0175 | -1.0731 |
| Hay on Wye | town | 52.0745 | -3.1243 |
| Hayle | town | 50.1871 | -5.4178 |
| Haywards Heath | town | 51.0000 | -0.1050 |
| Hazel Grove | town | 53.3768 | -2.1178 |
| Heanor | town | 53.0146 | -1.3575 |
| Heathfield | town | 50.9717 | 0.2517 |
| Hebburn | town | 54.9726 | -1.5173 |
| Hebden Bridge | town | 53.7406 | -2.0092 |
| Heckmondwike | town | 53.7074 | -1.6755 |
| Hedge End | town | 50.9154 | -1.3071 |
| Hednesford | town | 52.7114 | -2.0025 |
| Hedon | town | 53.7411 | -0.2019 |
| Helensburgh | town | 56.0033 | -4.7343 |
| Helmsley | town | 54.2462 | -1.0613 |
| Helston | town | 50.1017 | -5.2730 |
| Hemel Hempstead | town | 51.7512 | -0.4725 |
| Hemsworth | town | 53.6133 | -1.3538 |
| Henley-in-Arden | town | 52.2907 | -1.7807 |
| Henley-on-Thames | town | 51.5376 | -0.9050 |
| Herne Bay | town | 51.3719 | 1.1307 |
| Hertford | town | 51.7957 | -0.0785 |
| Hessle | town | 53.7232 | -0.4349 |
| Heswall | town | 53.3283 | -3.1002 |
| Hetton-le-Hole | town | 54.8213 | -1.4528 |
| Hexham | town | 54.9715 | -2.1018 |
| Heysham | town | 54.0408 | -2.8940 |
| Heysham | town | 54.0495 | -2.8903 |
| Heywood | town | 53.5968 | -2.2240 |
| High Bentham | town | 54.1184 | -2.5094 |
| High Wycombe | town | 51.6317 | -0.7560 |
| Higham Ferrers | town | 52.3060 | -0.5923 |
| Highbridge | town | 51.2195 | -2.9752 |
| Highcliffe-on-Sea | town | 50.7422 | -1.6968 |
| Highworth | town | 51.6305 | -1.7113 |
| Hinckley | town | 52.5411 | -1.3729 |
| Hindley | town | 53.5335 | -2.5778 |
| Hingham | town | 52.5797 | 0.9846 |
| Hitchin | town | 51.9487 | -0.2779 |
| Hoddesdon | town | 51.7617 | -0.0113 |
| Holbeach | town | 52.8042 | 0.0180 |
| Holmfirth | town | 53.5703 | -1.7870 |
| Holsworthy | town | 50.8124 | -4.3526 |
| Holt | town | 52.9054 | 1.0928 |
| Holyhead | town | 53.3107 | -4.6331 |
| Holytown | town | 55.8213 | -3.9768 |
| Holywell | town | 53.2714 | -3.2213 |
| Holywood | town | 54.6405 | -5.8362 |
| Honiton | town | 50.7997 | -3.1891 |
| Hook | town | 51.2831 | -0.9594 |
| Horley | town | 51.1717 | -0.1641 |
| Horncastle | town | 53.2087 | -0.1169 |
| Hornsea | town | 53.9135 | -0.1689 |
| Horsforth | town | 53.8392 | -1.6400 |
| Horsham | town | 51.0630 | -0.3295 |
| Horwich | town | 53.5972 | -2.5469 |
| Houghton Regis | town | 51.9047 | -0.5198 |
| Houghton-le-Spring | town | 54.8406 | -1.4699 |
| Hounslow | town | 51.4686 | -0.3614 |
| Hove | town | 50.8287 | -0.1746 |
| Howden | town | 53.7473 | -0.8622 |
| Hoylake | town | 53.3918 | -3.1783 |
| Hoyland | town | 53.5007 | -1.4381 |
| Hucknall | town | 53.0384 | -1.2035 |
| Huddersfield | town | 53.6467 | -1.7822 |
| Hugh Town | town | 49.9146 | -6.3154 |
| Hungerford | town | 51.4148 | -1.5156 |
| Hunstanton | town | 52.9394 | 0.4902 |
| Huntingdon | town | 52.3305 | -0.1844 |
| Huntly | town | 57.4475 | -2.7864 |
| Huyton | town | 53.4115 | -2.8382 |
| Hyde | town | 53.4509 | -2.0783 |
| Hythe | town | 50.8698 | -1.3983 |
| Hythe | town | 51.0692 | 1.0840 |
| Ilford | town | 51.5583 | 0.0712 |
| Ilfracombe | town | 51.2077 | -4.1255 |
| Ilkeston | town | 52.9708 | -1.3092 |
| Ilkley | town | 53.9257 | -1.8244 |
| Ilminster | town | 50.9267 | -2.9103 |
| Immingham | town | 53.6160 | -0.2137 |
| Ingatestone | town | 51.6711 | 0.3859 |
| Ingleby Barwick | town | 54.5180 | -1.3179 |
| Innerleithen | town | 55.6191 | -3.0634 |
| Inveraray | town | 56.2304 | -5.0731 |
| Inverbervie | town | 56.8445 | -2.2806 |
| Invergordon | town | 57.6884 | -4.1692 |
| Inverkeithing | town | 56.0309 | -3.3977 |
| Inverurie | town | 57.2839 | -2.3743 |
| Ipswich | town | 52.0579 | 1.1528 |
| Irlam | town | 53.4488 | -2.4224 |
| Irthlingborough | town | 52.3262 | -0.6128 |
| Irvine | town | 55.6131 | -4.6696 |
| Irvinestown | town | 54.4720 | -7.6335 |
| Isleworth | town | 51.4685 | -0.3260 |
| Ivybridge | town | 50.3918 | -3.9178 |
| Jarrow | town | 54.9813 | -1.4908 |
| Jedburgh | town | 55.4776 | -2.5554 |
| Johnstone | town | 55.8365 | -4.5123 |
| Keady | town | 54.2484 | -6.7051 |
| Kearsley | town | 53.5401 | -2.3780 |
| Keighley | town | 53.8684 | -1.9021 |
| Keith | town | 57.5427 | -2.9523 |
| Kelso | town | 55.5984 | -2.4338 |
| Kelty | town | 56.1332 | -3.3798 |
| Kemnay | town | 57.2348 | -2.4462 |
| Kempston | town | 52.1192 | -0.4930 |
| Kendal | town | 54.3290 | -2.7472 |
| Kenilworth | town | 52.3451 | -1.5816 |
| Kesgrave | town | 52.0631 | 1.2371 |
| Keswick | town | 54.6010 | -3.1376 |
| Kettering | town | 52.3994 | -0.7280 |
| Keynsham | town | 51.4152 | -2.4983 |
| Kidderminster | town | 52.3881 | -2.2479 |
| Kidlington | town | 51.8235 | -1.2885 |
| Kidsgrove | town | 53.0878 | -2.2386 |
| Kidwelly | town | 51.7364 | -4.3062 |
| Kilbirnie | town | 55.7551 | -4.6855 |
| Kilkeel | town | 54.0627 | -6.0060 |
| Killamarsh | town | 53.3236 | -1.3184 |
| Killyleagh | town | 54.3991 | -5.6505 |
| Kilmarnock | town | 55.6101 | -4.4965 |
| Kilsyth | town | 55.9765 | -4.0560 |
| Kilwinning | town | 55.6540 | -4.6992 |
| Kimberley | town | 52.9980 | -1.2595 |
| Kincardine | town | 56.0684 | -3.7185 |
| King's Lynn | town | 52.7539 | 0.3955 |
| Kinghorn | town | 56.0707 | -3.1742 |
| Kings Langley | town | 51.7136 | -0.4503 |
| Kingsbridge | town | 50.2849 | -3.7790 |
| Kingsbury | town | 52.5645 | -1.6830 |
| Kingsteignton | town | 50.5496 | -3.5956 |
| Kingston upon Thames | town | 51.4096 | -0.3063 |
| Kingswood | town | 51.4627 | -2.5084 |
| Kington | town | 52.2029 | -3.0289 |
| Kingussie | town | 57.0803 | -4.0512 |
| Kinmel Bay | town | 53.3120 | -3.5169 |
| Kinross | town | 56.2034 | -3.4215 |
| Kintore | town | 57.2370 | -2.3455 |
| Kippax | town | 53.7701 | -1.3702 |
| Kirkby | town | 53.4821 | -2.8886 |
| Kirkby Lonsdale | town | 54.2019 | -2.5967 |
| Kirkby Stephen | town | 54.4734 | -2.3486 |
| Kirkby-in-Ashfield | town | 53.0999 | -1.2449 |
| Kirkbymoorside | town | 54.2705 | -0.9325 |
| Kirkcaldy | town | 56.1110 | -3.1582 |
| Kirkcudbright | town | 54.8353 | -4.0544 |
| Kirkham | town | 53.7827 | -2.8715 |
| Kirkintilloch | town | 55.9384 | -4.1549 |
| Kirkliston | town | 55.9561 | -3.4019 |
| Kirkmuirhill | town | 55.6662 | -3.9197 |
| Kirkwall | town | 58.9817 | -2.9603 |
| Kirriemuir | town | 56.6731 | -3.0044 |
| Kirton in Lindsey | town | 53.4764 | -0.5891 |
| Knaresborough | town | 54.0079 | -1.4668 |
| Knighton | town | 52.3443 | -3.0496 |
| Knottingley | town | 53.7092 | -1.2383 |
| Knutsford | town | 53.3034 | -2.3706 |
| Lakenheath | town | 52.4176 | 0.5180 |
| Lampeter | town | 52.1131 | -4.0788 |
| Lanark | town | 55.6736 | -3.7780 |
| Langholm | town | 55.1506 | -2.9983 |
| Langley Mill | town | 53.0206 | -1.3357 |
| Langport | town | 51.0376 | -2.8280 |
| Larbert | town | 56.0214 | -3.8306 |
| Largs | town | 55.7949 | -4.8695 |
| Larkhall | town | 55.7401 | -3.9746 |
| Larne | town | 54.8509 | -5.8183 |
| Laugharne | town | 51.7700 | -4.4647 |
| Launceston | town | 50.6365 | -4.3604 |
| Laurencekirk | town | 56.8323 | -2.4680 |
| Leatherhead | town | 51.2955 | -0.3293 |
| Lechlade | town | 51.6945 | -1.6922 |
| Ledbury | town | 52.0358 | -2.4288 |
| Lee | town | 51.4566 | 0.0115 |
| Leek | town | 53.1058 | -2.0243 |
| Leigh | town | 53.4960 | -2.5171 |
| Leigh on Sea | town | 51.5421 | 0.6474 |
| Leighton Buzzard | town | 51.9166 | -0.6621 |
| Leiston | town | 52.2065 | 1.5764 |
| Lennoxtown | town | 55.9731 | -4.1992 |
| Lenzie | town | 55.9220 | -4.1528 |
| Leominster | town | 52.2274 | -2.7375 |
| Lerwick | town | 60.1531 | -1.1427 |
| Lesmahagow | town | 55.6392 | -3.8865 |
| Letchworth | town | 51.9795 | -0.2295 |
| Letchworth | town | 51.9800 | -0.2234 |
| Leuchars | town | 56.3814 | -2.8839 |
| Leven | town | 56.1954 | -2.9969 |
| Lewes | town | 50.8741 | 0.0121 |
| Lewisham | town | 51.4624 | -0.0102 |
| Leyburn | town | 54.3098 | -1.8296 |
| Leyland | town | 53.6905 | -2.6991 |
| Lifford | town | 54.8327 | -7.4835 |
| Lightwater | town | 51.3511 | -0.6646 |
| Limavady | town | 55.0505 | -6.9505 |
| Linlithgow | town | 55.9772 | -3.6006 |
| Linslade | town | 51.9171 | -0.6760 |
| Linwood | town | 55.8481 | -4.4886 |
| Liskeard | town | 50.4546 | -4.4644 |
| Lisnaskea | town | 54.2519 | -7.4425 |
| Litherland | town | 53.4721 | -2.9957 |
| Littleborough | town | 53.6410 | -2.0914 |
| Littlehampton | town | 50.8096 | -0.5424 |
| Littleport | town | 52.4570 | 0.3066 |
| Liversedge | town | 53.7125 | -1.6943 |
| Livingston | town | 55.8830 | -3.5176 |
| Llanberis | town | 53.1213 | -4.1277 |
| Llandeilo | town | 51.8854 | -3.9925 |
| Llandovery | town | 51.9955 | -3.7977 |
| Llandrindod | town | 52.2405 | -3.3794 |
| Llandudno | town | 53.3225 | -3.8243 |
| Llandudno Junction | town | 53.2871 | -3.8105 |
| Llanelli | town | 51.6797 | -4.1620 |
| Llanfairfechan | town | 53.2532 | -3.9751 |
| Llangefni | town | 53.2561 | -4.3115 |
| Llangollen | town | 52.9694 | -3.1711 |
| Llanidloes | town | 52.4482 | -3.5411 |
| Llanrwst | town | 53.1415 | -3.7939 |
| Llantrisant | town | 51.5413 | -3.3748 |
| Llantwit Major | town | 51.4083 | -3.4858 |
| Llanwrtyd Wells | town | 52.1045 | -3.6387 |
| Loanhead | town | 55.8781 | -3.1488 |
| Lochgelly | town | 56.1265 | -3.3091 |
| Lochgilphead | town | 56.0375 | -5.4331 |
| Lochmaben | town | 55.1289 | -3.4413 |
| Lockerbie | town | 55.1219 | -3.3552 |
| Loddon | town | 52.5350 | 1.4817 |
| Loftus | town | 54.5537 | -0.8853 |
| Long Eaton | town | 52.8986 | -1.2708 |
| Long Stratton | town | 52.4878 | 1.2331 |
| Long Sutton | town | 52.7856 | 0.1217 |
| Longniddry | town | 55.9750 | -2.8951 |
| Longridge | town | 53.8299 | -2.6033 |
| Longton | town | 52.9888 | -2.1357 |
| Longtown | town | 55.0092 | -2.9714 |
| Looe | town | 50.3523 | -4.4542 |
| Lossiemouth | town | 57.7221 | -3.2815 |
| Lostwithiel | town | 50.4075 | -4.6678 |
| Loughborough | town | 52.7724 | -1.2078 |
| Loughor | town | 51.6654 | -4.0678 |
| Loughton | town | 51.6467 | 0.0544 |
| Louth | town | 53.3675 | -0.0022 |
| Lowestoft | town | 52.4766 | 1.7538 |
| Lowton | town | 53.4720 | -2.5698 |
| Ludgershall | town | 51.2556 | -1.6222 |
| Ludlow | town | 52.3680 | -2.7193 |
| Lurgan | town | 54.4608 | -6.3293 |
| Lurgan | town | 54.4634 | -6.3353 |
| Luton | town | 51.8784 | -0.4153 |
| Lutterworth | town | 52.4552 | -1.1998 |
| Lydd | town | 50.9510 | 0.9065 |
| Lydney | town | 51.7259 | -2.5314 |
| Lyme Regis | town | 50.7253 | -2.9346 |
| Lymington | town | 50.7584 | -1.5427 |
| Lynton | town | 51.2294 | -3.8365 |
| Lytham | town | 53.7388 | -2.9652 |
| Lytham St Annes | town | 53.7485 | -2.9991 |
| Mablethorpe | town | 53.3408 | 0.2607 |
| Macclesfield | town | 53.2607 | -2.1255 |
| Macduff | town | 57.6702 | -2.4944 |
| Machynlleth | town | 52.5905 | -3.8518 |
| Madeley | town | 52.6362 | -2.4502 |
| Maesteg | town | 51.6092 | -3.6580 |
| Maghera | town | 54.8448 | -6.6719 |
| Magherafelt | town | 54.7545 | -6.6078 |
| Maghull | town | 53.5176 | -2.9443 |
| Maidenhead | town | 51.5227 | -0.7197 |
| Maidstone | town | 51.2748 | 0.5232 |
| Maldon | town | 51.7312 | 0.6792 |
| Malmesbury | town | 51.5838 | -2.0980 |
| Maltby | town | 53.4235 | -1.1968 |
| Malton | town | 54.1392 | -0.7995 |
| Malvern | town | 52.1160 | -2.3259 |
| Manningtree | town | 51.9451 | 1.0630 |
| Mansfield | town | 53.1444 | -1.1964 |
| Mansfield Woodhouse | town | 53.1654 | -1.1919 |
| Marazion | town | 50.1239 | -5.4728 |
| March | town | 52.5506 | 0.0880 |
| Margate | town | 51.3878 | 1.3820 |
| Market Bosworth | town | 52.6240 | -1.4018 |
| Market Deeping | town | 52.6754 | -0.3175 |
| Market Drayton | town | 52.9045 | -2.4918 |
| Market Harborough | town | 52.4777 | -0.9209 |
| Market Rasen | town | 53.3879 | -0.3377 |
| Market Warsop | town | 53.2053 | -1.1525 |
| Market Weighton | town | 53.8644 | -0.6680 |
| Markinch | town | 56.2030 | -3.1325 |
| Marlborough | town | 51.4202 | -1.7318 |
| Marlow | town | 51.5719 | -0.7770 |
| Marple | town | 53.3930 | -2.0693 |
| Maryport | town | 54.7142 | -3.4983 |
| Masham | town | 54.2220 | -1.6565 |
| Matlock | town | 53.1375 | -1.5545 |
| Mauchline | town | 55.5160 | -4.3791 |
| Maybole | town | 55.3551 | -4.6801 |
| Mayfield | town | 55.8726 | -3.0393 |
| Melksham | town | 51.3726 | -2.1374 |
| Melrose | town | 55.5976 | -2.7200 |
| Meltham | town | 53.5919 | -1.8504 |
| Melton Mowbray | town | 52.7646 | -0.8869 |
| Mere | town | 51.0894 | -2.2684 |
| Merthyr Tydfil | town | 51.7456 | -3.3786 |
| Methil | town | 56.1849 | -3.0133 |
| Mexborough | town | 53.4937 | -1.2910 |
| Middleham | town | 54.2854 | -1.8056 |
| Middlesbrough | town | 54.5491 | -1.2221 |
| Middlesbrough | town | 54.5760 | -1.2344 |
| Middleton | town | 53.5488 | -2.1994 |
| Middleton-in-Teesdale | town | 54.6240 | -2.0829 |
| Middlewich | town | 53.1927 | -2.4453 |
| Middleyard | town | 51.7264 | -2.2646 |
| Midhurst | town | 50.9842 | -0.7404 |
| Midsomer Norton | town | 51.2866 | -2.4808 |
| Mildenhall | town | 52.3456 | 0.5128 |
| Milford Haven | town | 51.7118 | -5.0293 |
| Millom | town | 54.2107 | -3.2719 |
| Millport | town | 55.7536 | -4.9286 |
| Milngavie | town | 55.9411 | -4.3178 |
| Milnrow | town | 53.6082 | -2.1099 |
| Milnthorpe | town | 54.2267 | -2.7722 |
| Minchinhampton | town | 51.7050 | -2.1865 |
| Minehead | town | 51.2058 | -3.4783 |
| Minster | town | 51.4217 | 0.8121 |
| Mirfield | town | 53.6732 | -1.6946 |
| Mitcheldean | town | 51.8640 | -2.4877 |
| Moffat | town | 55.3332 | -3.4444 |
| Moira | town | 54.4793 | -6.2302 |
| Mold | town | 53.1666 | -3.1414 |
| Molesey | town | 51.4029 | -0.3713 |
| Monifieth | town | 56.4818 | -2.8180 |
| Monmouth | town | 51.8099 | -2.7160 |
| Montgomery | town | 52.5620 | -3.1475 |
| Montrose | town | 56.7114 | -2.4682 |
| Moodiesburn | town | 55.9136 | -4.0845 |
| Morecambe | town | 54.0721 | -2.8651 |
| Moreton | town | 53.4009 | -3.1132 |
| Moreton-in-Marsh | town | 51.9906 | -1.7023 |
| Moretonhampstead | town | 50.6612 | -3.7668 |
| Morley | town | 53.7441 | -1.5989 |
| Morpeth | town | 55.1675 | -1.6907 |
| Mossley | town | 53.5131 | -2.0358 |
| Motherwell | town | 55.7893 | -3.9904 |
| Mountain Ash | town | 51.6821 | -3.3764 |
| Much Wenlock | town | 52.5956 | -2.5579 |
| Muir of Ord | town | 57.5177 | -4.4584 |
| Musselburgh | town | 55.9421 | -3.0539 |
| Nailsea | town | 51.4334 | -2.7585 |
| Nailsworth | town | 51.6949 | -2.2183 |
| Nairn | town | 57.5850 | -3.8681 |
| Nantwich | town | 53.0671 | -2.5221 |
| Nantyglo | town | 51.7895 | -3.1727 |
| Narberth | town | 51.7980 | -4.7427 |
| Neath | town | 51.6628 | -3.8039 |
| Needham Market | town | 52.1529 | 1.0528 |
| Neilston | town | 55.7847 | -4.4264 |
| Nelson | town | 53.8363 | -2.2117 |
| Neston | town | 53.2905 | -3.0638 |
| Netherfield | town | 52.9637 | -1.0784 |
| New Alresford | town | 51.0906 | -1.1614 |
| New Cumnock | town | 55.3941 | -4.1850 |
| New Ferry | town | 53.3619 | -2.9943 |
| New Mills | town | 53.3654 | -2.0013 |
| New Milton | town | 50.7531 | -1.6551 |
| New Romney | town | 50.9851 | 0.9427 |
| New Stevenston | town | 55.8128 | -3.9777 |
| New Tredegar | town | 51.7204 | -3.2407 |
| Newark on Trent | town | 53.0762 | -0.8092 |
| Newarthill | town | 55.8141 | -3.9420 |
| Newbridge | town | 51.6654 | -3.1442 |
| Newburgh | town | 56.3510 | -3.2376 |
| Newbury | town | 51.4020 | -1.3242 |
| Newcastle | town | 54.2118 | -5.8897 |
| Newcastle Emlyn | town | 52.0390 | -4.4689 |
| Newcastle-under-Lyme | town | 53.0103 | -2.2261 |
| Newent | town | 51.9308 | -2.4054 |
| Newhaven | town | 50.7945 | 0.0484 |
| Newmains | town | 55.7828 | -3.8791 |
| Newmarket | town | 52.2443 | 0.4066 |
| Newmilns | town | 55.6075 | -4.3245 |
| Newport | town | 50.7004 | -1.2952 |
| Newport | town | 52.0163 | -4.8329 |
| Newport | town | 52.7689 | -2.3784 |
| Newport Pagnell | town | 52.0864 | -0.7237 |
| Newport-on-Tay | town | 56.4397 | -2.9417 |
| Newquay | town | 50.4134 | -5.0849 |
| Newsham | town | 55.1122 | -1.5298 |
| Newton Abbot | town | 50.5296 | -3.6112 |
| Newton Aycliffe | town | 54.6219 | -1.5663 |
| Newton Mearns | town | 55.7727 | -4.3342 |
| Newton Stewart | town | 54.9590 | -4.4837 |
| Newton-le-Willows | town | 53.4531 | -2.6263 |
| Newtongrange | town | 55.8664 | -3.0666 |
| Newtonhill | town | 57.0321 | -2.1503 |
| Newtown | town | 52.5136 | -3.3144 |
| Newtownabbey | town | 54.6779 | -5.9249 |
| Newtownards | town | 54.5934 | -5.6961 |
| Neyland | town | 51.7100 | -4.9511 |
| Normanton | town | 53.6991 | -1.4194 |
| North Berwick | town | 56.0581 | -2.7209 |
| North Hykeham | town | 53.1870 | -0.5877 |
| North Petherton | town | 51.0924 | -3.0151 |
| North Shields | town | 55.0088 | -1.4471 |
| North Tawton | town | 50.7996 | -3.8955 |
| North Walsham | town | 52.8213 | 1.3862 |
| Northallerton | town | 54.3405 | -1.4345 |
| Northam | town | 51.0401 | -4.2136 |
| Northampton | town | 52.2379 | -0.8964 |
| Northfleet | town | 51.4432 | 0.3363 |
| Northleach | town | 51.8300 | -1.8372 |
| Northolt | town | 51.5466 | -0.3696 |
| Northstowe | town | 52.2871 | 0.0553 |
| Northwich | town | 53.2602 | -2.5145 |
| Norton-on-Derwent | town | 54.1280 | -0.7850 |
| Nuneaton | town | 52.5228 | -1.4680 |
| Oadby | town | 52.5985 | -1.0824 |
| Oakengates | town | 52.6952 | -2.4521 |
| Oakham | town | 52.6697 | -0.7273 |
| Oban | town | 56.4120 | -5.4724 |
| Okehampton | town | 50.7377 | -4.0003 |
| Old Hill | town | 52.4756 | -2.0673 |
| Oldbury | town | 52.5039 | -2.0164 |
| Oldham | town | 53.5416 | -2.1148 |
| Oldmeldrum | town | 57.3350 | -2.3197 |
| Ollerton | town | 53.1994 | -1.0231 |
| Olney | town | 52.1540 | -0.7017 |
| Omagh | town | 54.5992 | -7.3030 |
| Orford | town | 52.0950 | 1.5344 |
| Ormskirk | town | 53.5674 | -2.8860 |
| Orpington | town | 51.3796 | 0.1054 |
| Ossett | town | 53.6780 | -1.5766 |
| Oswaldtwistle | town | 53.7398 | -2.3988 |
| Oswestry | town | 52.8603 | -3.0548 |
| Otley | town | 53.9055 | -1.6939 |
| Ottery St Mary | town | 50.7513 | -3.2784 |
| Oundle | town | 52.4809 | -0.4674 |
| Oxted | town | 51.2567 | -0.0042 |
| Paddock Wood | town | 51.1810 | 0.3890 |
| Padiham | town | 53.8004 | -2.3134 |
| Padstow | town | 50.5404 | -4.9370 |
| Paignton | town | 50.4377 | -3.5633 |
| Painswick | town | 51.7857 | -2.1947 |
| Paisley | town | 55.8456 | -4.4240 |
| Partington | town | 53.4177 | -2.4298 |
| Patchway | town | 51.5316 | -2.5766 |
| Pateley Bridge | town | 54.0871 | -1.7596 |
| Peacehaven | town | 50.7962 | -0.0027 |
| Peebles | town | 55.6518 | -3.1886 |
| Pembroke | town | 51.6754 | -4.9145 |
| Pembroke Dock | town | 51.6935 | -4.9392 |
| Penarth | town | 51.4357 | -3.1751 |
| Pencoed | town | 51.5248 | -3.5033 |
| Pendlebury | town | 53.5162 | -2.3307 |
| Penicuik | town | 55.8272 | -3.2218 |
| Penistone | town | 53.5247 | -1.6294 |
| Penkridge | town | 52.7247 | -2.1128 |
| Penmaenmawr | town | 53.2681 | -3.9200 |
| Penrith | town | 54.6639 | -2.7522 |
| Penryn | town | 50.1686 | -5.1034 |
| Penwortham | town | 53.7498 | -2.7302 |
| Penzance | town | 50.1195 | -5.5352 |
| Pershore | town | 52.1097 | -2.0755 |
| Peterhead | town | 57.5053 | -1.7813 |
| Peterlee | town | 54.7619 | -1.3321 |
| Petersfield | town | 51.0025 | -0.9392 |
| Petworth | town | 50.9863 | -0.6101 |
| Pickering | town | 54.2457 | -0.7766 |
| Pitlochry | town | 56.7036 | -3.7355 |
| Plympton | town | 50.3898 | -4.0586 |
| Pocklington | town | 53.9316 | -0.7761 |
| Polegate | town | 50.8232 | 0.2455 |
| Pontardawe | town | 51.7220 | -3.8489 |
| Pontarddulais | town | 51.7150 | -4.0404 |
| Pontefract | town | 53.6917 | -1.3106 |
| Ponteland | town | 55.0499 | -1.7435 |
| Pontycymer | town | 51.6089 | -3.5798 |
| Pontypool | town | 51.7017 | -3.0405 |
| Pontypridd | town | 51.6001 | -3.3449 |
| Poole | town | 50.7180 | -1.9815 |
| Port Glasgow | town | 55.9343 | -4.6898 |
| Port Talbot | town | 51.5952 | -3.7824 |
| Portadown | town | 54.4242 | -6.4412 |
| Porth | town | 51.6126 | -3.4086 |
| Porthaethwy | town | 53.2259 | -4.1631 |
| Porthcawl | town | 51.4796 | -3.7041 |
| Porthleven | town | 50.0849 | -5.3167 |
| Porthmadog | town | 52.9256 | -4.1297 |
| Portishead | town | 51.4853 | -2.7683 |
| Portlethen | town | 57.0611 | -2.1348 |
| Portree | town | 57.4130 | -6.1944 |
| Portrush | town | 55.2045 | -6.6529 |
| Portslade by Sea | town | 50.8330 | -0.2070 |
| Portsoy | town | 57.6816 | -2.6907 |
| Portstewart | town | 55.1829 | -6.7187 |
| Potters Bar | town | 51.6959 | -0.1849 |
| Poulton-le-Fylde | town | 53.8462 | -2.9905 |
| Poynton | town | 53.3492 | -2.1174 |
| Prescot | town | 53.4276 | -2.8043 |
| Prestatyn | town | 53.3346 | -3.4030 |
| Presteigne | town | 52.2724 | -3.0060 |
| Prestonpans | town | 55.9594 | -2.9842 |
| Prestwich | town | 53.5304 | -2.2960 |
| Prestwick | town | 55.4983 | -4.6113 |
| Princes Risborough | town | 51.7222 | -0.8338 |
| Prudhoe | town | 54.9616 | -1.8511 |
| Pudsey | town | 53.7966 | -1.6629 |
| Pwllheli | town | 52.8879 | -4.4188 |
| Pyle | town | 51.5288 | -3.6933 |
| Quedgeley | town | 51.8274 | -2.2773 |
| Radcliffe | town | 53.5593 | -2.3262 |
| Radstock | town | 51.2919 | -2.4476 |
| Rainham | town | 51.3633 | 0.6084 |
| Ramsbottom | town | 53.6484 | -2.3157 |
| Ramsey | town | 52.4494 | -0.1021 |
| Ramsgate | town | 51.3335 | 1.4197 |
| Randalstown | town | 54.7499 | -6.3198 |
| Rathfriland | town | 54.2382 | -6.1603 |
| Raunds | town | 52.3422 | -0.5345 |
| Rawmarsh | town | 53.4599 | -1.3377 |
| Rawtenstall | town | 53.7013 | -2.2863 |
| Rayleigh | town | 51.5869 | 0.6063 |
| Reading | town | 51.4564 | -0.9701 |
| Redcar | town | 54.6179 | -1.0688 |
| Redditch | town | 52.3058 | -1.9417 |
| Redhill | town | 51.2405 | -0.1683 |
| Redruth | town | 50.2334 | -5.2277 |
| Reepham | town | 52.7627 | 1.1111 |
| Reigate | town | 51.2377 | -0.2057 |
| Renfrew | town | 55.8776 | -4.3889 |
| Retford | town | 53.3231 | -0.9425 |
| Rhayader | town | 52.2995 | -3.5100 |
| Rhyl | town | 53.3207 | -3.4907 |
| Rhymney | town | 51.7615 | -3.2869 |
| Richmond | town | 51.4614 | -0.3033 |
| Richmond | town | 54.4031 | -1.7374 |
| Rickmansworth | town | 51.6390 | -0.4718 |
| Ringwood | town | 50.8469 | -1.7914 |
| Ripley | town | 53.0515 | -1.4026 |
| Ripponden | town | 53.6730 | -1.9426 |
| Risca | town | 51.6120 | -3.0965 |
| Rishton | town | 53.7677 | -2.4178 |
| Rochdale | town | 53.6154 | -2.1558 |
| Rochester | town | 51.3884 | 0.5049 |
| Rochford | town | 51.5839 | 0.7056 |
| Romford | town | 51.5761 | 0.1823 |
| Romsey | town | 50.9891 | -1.4999 |
| Ross-on-Wye | town | 51.9141 | -2.5838 |
| Rosyth | town | 56.0389 | -3.4207 |
| Rothbury | town | 55.3096 | -1.9117 |
| Rotherham | town | 53.4310 | -1.3552 |
| Rothesay | town | 55.8373 | -5.0522 |
| Rothwell | town | 52.4225 | -0.7987 |
| Rothwell | town | 53.7494 | -1.4782 |
| Rowley Regis | town | 52.4833 | -2.0674 |
| Royal Leamington Spa | town | 52.2913 | -1.5364 |
| Royal Tunbridge Wells | town | 51.1371 | 0.2673 |
| Royal Wootton Bassett | town | 51.5418 | -1.9047 |
| Royston | town | 52.0473 | -0.0246 |
| Royton | town | 53.5652 | -2.1236 |
| Rugby | town | 52.3727 | -1.2620 |
| Rugeley | town | 52.7589 | -1.9362 |
| Ruislip | town | 51.5776 | -0.4279 |
| Runcorn | town | 53.3421 | -2.7335 |
| Rushden | town | 52.2912 | -0.5988 |
| Rutherglen | town | 55.8284 | -4.2134 |
| Ruthin | town | 53.1116 | -3.3052 |
| Ryde | town | 50.7300 | -1.1604 |
| Rye | town | 50.9512 | 0.7328 |
| Ryton | town | 54.9728 | -1.7627 |
| Saffron Walden | town | 52.0216 | 0.2411 |
| Saintfield | town | 54.4604 | -5.8326 |
| Salcombe | town | 50.2388 | -3.7726 |
| Sale | town | 53.4245 | -2.3184 |
| Saltash | town | 50.4087 | -4.2112 |
| Saltburn by the Sea | town | 54.5847 | -0.9741 |
| Saltcoats | town | 55.6332 | -4.7888 |
| Sandbach | town | 53.1439 | -2.3623 |
| Sandhurst | town | 51.3435 | -0.7740 |
| Sandiacre | town | 52.9233 | -1.2892 |
| Sandown | town | 50.6547 | -1.1530 |
| Sandwich | town | 51.2752 | 1.3408 |
| Sandy | town | 52.1292 | -0.2884 |
| Sanquhar | town | 55.3677 | -3.9237 |
| Saundersfoot | town | 51.7109 | -4.6998 |
| Sawbridgeworth | town | 51.8154 | 0.1486 |
| Saxmundham | town | 52.2142 | 1.4918 |
| Scalloway | town | 60.1371 | -1.2753 |
| Scarborough | town | 54.2820 | -0.4012 |
| Scone | town | 56.4205 | -3.3992 |
| Scunthorpe | town | 53.5922 | -0.6451 |
| Seaford | town | 50.7723 | 0.1023 |
| Seaham | town | 54.8372 | -1.3356 |
| Seaton | town | 50.7046 | -3.0705 |
| Sedbergh | town | 54.3236 | -2.5284 |
| Selby | town | 53.7840 | -1.0688 |
| Selkirk | town | 55.5471 | -2.8415 |
| Selsey | town | 50.7328 | -0.7923 |
| Settle | town | 54.0691 | -2.2764 |
| Sevenoaks | town | 51.2720 | 0.1914 |
| Shaftesbury | town | 51.0061 | -2.1961 |
| Shanklin | town | 50.6288 | -1.1779 |
| Shaw | town | 53.5782 | -2.0935 |
| Sheerness | town | 51.4399 | 0.7621 |
| Shefford | town | 52.0384 | -0.3355 |
| Shepshed | town | 52.7716 | -1.2902 |
| Shepton Mallet | town | 51.1910 | -2.5461 |
| Sherborne | town | 50.9503 | -2.5179 |
| Sherburn in Elmet | town | 53.7976 | -1.2519 |
| Sheringham | town | 52.9439 | 1.2126 |
| Shifnal | town | 52.6676 | -2.3730 |
| Shildon | town | 54.6326 | -1.6486 |
| Shipley | town | 53.8322 | -1.7780 |
| Shipston-on-Stour | town | 52.0630 | -1.6247 |
| Shirebrook | town | 53.2063 | -1.2205 |
| Shirley | town | 52.4112 | -1.8277 |
| Shoeburyness | town | 51.5297 | 0.7962 |
| Shoreham-by-Sea | town | 50.8322 | -0.2747 |
| Shotton | town | 53.2107 | -3.0372 |
| Shotts | town | 55.8197 | -3.8073 |
| Shrewsbury | town | 52.7077 | -2.7541 |
| Sidcup | town | 51.4264 | 0.1010 |
| Sidmouth | town | 50.6790 | -3.2377 |
| Silloth | town | 54.8692 | -3.3869 |
| Silsden | town | 53.9132 | -1.9375 |
| Sittingbourne | town | 51.3397 | 0.7342 |
| Skegness | town | 53.1437 | 0.3429 |
| Skelmersdale | town | 53.5502 | -2.7751 |
| Skelton-in-Cleveland | town | 54.5609 | -0.9839 |
| Skipton | town | 53.9618 | -2.0160 |
| Sleaford | town | 52.9997 | -0.4096 |
| Slough | town | 51.5111 | -0.5941 |
| Smethwick | town | 52.4968 | -1.9739 |
| Snaith | town | 53.6922 | -1.0297 |
| Snodland | town | 51.3296 | 0.4426 |
| Soham | town | 52.3334 | 0.3387 |
| Solihull | town | 52.4130 | -1.7769 |
| Somerton | town | 51.0537 | -2.7315 |
| South Cave | town | 53.7694 | -0.6023 |
| South Elmsall | town | 53.5975 | -1.2810 |
| South Molton | town | 51.0171 | -3.8331 |
| South Ockendon | town | 51.5094 | 0.2828 |
| South Queensferry | town | 55.9902 | -3.3967 |
| South Shields | town | 54.9987 | -1.4322 |
| South Woodham Ferrers | town | 51.6440 | 0.6177 |
| Southall | town | 51.5112 | -0.3755 |
| Southam | town | 52.2531 | -1.3884 |
| Southport | town | 53.6487 | -3.0045 |
| Southwell | town | 53.0782 | -0.9551 |
| Southwick | town | 50.8345 | -0.2383 |
| Southwold | town | 52.3261 | 1.6793 |
| Sowerby Bridge | town | 53.7098 | -1.9088 |
| Spalding | town | 52.7876 | -0.1526 |
| Spennymoor | town | 54.6996 | -1.6012 |
| Spilsby | town | 53.1734 | 0.0946 |
| St Andrews | town | 56.3404 | -2.7950 |
| St Austell | town | 50.3381 | -4.7942 |
| St Blazey | town | 50.3630 | -4.7157 |
| St Clears | town | 51.8207 | -4.4947 |
| St Columb Major | town | 50.4345 | -4.9402 |
| St Helens | town | 53.4535 | -2.7343 |
| St Ives | town | 50.2149 | -5.4795 |
| St Ives | town | 52.3239 | -0.0742 |
| St Just | town | 50.1244 | -5.6797 |
| St Leonards | town | 50.8521 | 0.5603 |
| St Neots | town | 52.2237 | -0.2619 |
| St Neots | town | 52.2276 | -0.2704 |
| Stafford | town | 52.8063 | -2.1164 |
| Staines-upon-Thames | town | 51.4340 | -0.5110 |
| Stainforth | town | 53.5960 | -1.0279 |
| Stalbridge | town | 50.9591 | -2.3762 |
| Stalham | town | 52.7718 | 1.5151 |
| Stalybridge | town | 53.4840 | -2.0562 |
| Stamford | town | 52.6520 | -0.4805 |
| Stanford-le-Hope | town | 51.5138 | 0.4252 |
| Stanhope | town | 54.7476 | -2.0068 |
| Stanley | town | 53.7132 | -1.4745 |
| Stanley | town | 54.8723 | -1.6963 |
| Stansted Mountfitchet | town | 51.9028 | 0.1998 |
| Stapleford | town | 52.9294 | -1.2740 |
| Staveley | town | 53.2683 | -1.3495 |
| Stenhousemuir | town | 56.0258 | -3.8163 |
| Stepps | town | 55.8909 | -4.1460 |
| Stevenage | town | 51.9017 | -0.2027 |
| Stevenston | town | 55.6406 | -4.7568 |
| Stewarton | town | 55.6803 | -4.5153 |
| Steyning | town | 50.8902 | -0.3302 |
| Steòrnabhagh | town | 58.2084 | -6.3881 |
| Stockbridge | town | 51.1141 | -1.4930 |
| Stockport | town | 53.4079 | -2.1602 |
| Stocksbridge | town | 53.4825 | -1.5908 |
| Stockton-on-Tees | town | 54.5641 | -1.3129 |
| Stoke | town | 53.0034 | -2.1847 |
| Stokesley | town | 54.4703 | -1.1908 |
| Stone | town | 52.9033 | -2.1478 |
| Stonehaven | town | 56.9640 | -2.2088 |
| Stonehouse | town | 51.7469 | -2.2831 |
| Stonehouse | town | 55.6982 | -3.9814 |
| Stony Stratford | town | 52.0568 | -0.8526 |
| Storrington | town | 50.9184 | -0.4556 |
| Stotfold | town | 52.0172 | -0.2294 |
| Stourbridge | town | 52.4578 | -2.1474 |
| Stourport-on-Severn | town | 52.3396 | -2.2812 |
| Stow-on-the-Wold | town | 51.9303 | -1.7230 |
| Stowmarket | town | 52.1878 | 0.9973 |
| Strabane | town | 54.8261 | -7.4628 |
| Stranraer | town | 54.9044 | -5.0262 |
| Stratford-upon-Avon | town | 52.1928 | -1.7063 |
| Strathaven | town | 55.6765 | -4.0658 |
| Stratton | town | 50.8311 | -4.5129 |
| Stretford | town | 53.4477 | -2.3234 |
| Stromness | town | 58.9614 | -3.2994 |
| Strood | town | 51.3959 | 0.4951 |
| Stroud | town | 51.7455 | -2.2181 |
| Stubbington | town | 50.8259 | -1.2139 |
| Sturminster Newton | town | 50.9274 | -2.3049 |
| Sudbury | town | 52.0401 | 0.7299 |
| Sunbury-on-Thames | town | 51.4077 | -0.4119 |
| Sutton | town | 51.3612 | -0.1921 |
| Sutton Coldfield | town | 52.5623 | -1.8240 |
| Sutton-in-Ashfield | town | 53.1252 | -1.2608 |
| Sutton-on-Sea | town | 53.3134 | 0.2809 |
| Swadlincote | town | 52.7737 | -1.5576 |
| Swaffham | town | 52.6481 | 0.6909 |
| Swanage | town | 50.6087 | -1.9572 |
| Swanley | town | 51.3963 | 0.1714 |
| Swindon | town | 51.5615 | -1.7854 |
| Swinton | town | 53.4865 | -1.3258 |
| Swinton | town | 53.5095 | -2.3418 |
| Sydenham | town | 51.4268 | -0.0524 |
| Syston | town | 52.6992 | -1.0730 |
| Tadcaster | town | 53.8853 | -1.2596 |
| Tadley | town | 51.3528 | -1.1401 |
| Tain | town | 57.8119 | -4.0551 |
| Tamworth | town | 52.6346 | -1.6948 |
| Taunton | town | 51.0148 | -3.1029 |
| Tavistock | town | 50.5496 | -4.1446 |
| Tayport | town | 56.4491 | -2.8807 |
| Teddington | town | 51.4278 | -0.3337 |
| Teignmouth | town | 50.5463 | -3.4958 |
| Telford | town | 52.6780 | -2.4514 |
| Tenbury Wells | town | 52.3085 | -2.5974 |
| Tenby | town | 51.6726 | -4.7050 |
| Tenterden | town | 51.0701 | 0.6888 |
| Tetbury | town | 51.6369 | -2.1594 |
| Tewkesbury | town | 51.9938 | -2.1550 |
| Thame | town | 51.7483 | -0.9782 |
| Thatcham | town | 51.4024 | -1.2574 |
| Thetford | town | 52.4156 | 0.7487 |
| Thirsk | town | 54.2328 | -1.3424 |
| Thornaby-on-Tees | town | 54.5401 | -1.2936 |
| Thornbury | town | 51.6078 | -2.5255 |
| Thorne | town | 53.6107 | -0.9641 |
| Thornhill | town | 55.2407 | -3.7649 |
| Thornliebank | town | 55.8073 | -4.3167 |
| Thornton | town | 53.8759 | -3.0122 |
| Thrapston | town | 52.3969 | -0.5369 |
| Thurnscoe | town | 53.5453 | -1.3080 |
| Thurso | town | 58.5928 | -3.5278 |
| Thurso | town | 58.5947 | -3.5206 |
| Tickhill | town | 53.4330 | -1.1092 |
| Tidworth | town | 51.2381 | -1.6642 |
| Tilbury | town | 51.4616 | 0.3637 |
| Tillicoultry | town | 56.1531 | -3.7415 |
| Tipton | town | 52.5290 | -2.0694 |
| Tiverton | town | 50.9026 | -3.4876 |
| Tobermory | town | 56.6228 | -6.0682 |
| Todmorden | town | 53.7137 | -2.0978 |
| Tonbridge | town | 51.1955 | 0.2751 |
| Tonypandy | town | 51.6247 | -3.4595 |
| Tonyrefail | town | 51.5833 | -3.4312 |
| Tooting | town | 51.4278 | -0.1680 |
| Topsham | town | 50.6851 | -3.4658 |
| Torpoint | town | 50.3757 | -4.1991 |
| Torquay | town | 50.4652 | -3.5211 |
| Totnes | town | 50.4323 | -3.6871 |
| Tottenham | town | 51.5977 | -0.0673 |
| Totton | town | 50.9196 | -1.4895 |
| Towcester | town | 52.1328 | -0.9895 |
| Tranent | town | 55.9445 | -2.9535 |
| Tredegar | town | 51.7733 | -3.2470 |
| Tregaron | town | 52.2200 | -3.9343 |
| Treharris | town | 51.6649 | -3.3058 |
| Treorchy | town | 51.6611 | -3.5042 |
| Tring | town | 51.7940 | -0.6609 |
| Troon | town | 55.5438 | -4.6639 |
| Trowbridge | town | 51.3200 | -2.2080 |
| Tullibody | town | 56.1352 | -3.8361 |
| Tunstall | town | 53.0585 | -2.2102 |
| Turriff | town | 57.5375 | -2.4641 |
| Tuxford | town | 53.2311 | -0.8985 |
| Twickenham | town | 51.4467 | -0.3282 |
| Tyldesley | town | 53.5145 | -2.4662 |
| Tynemouth | town | 55.0178 | -1.4256 |
| Tywyn | town | 52.5861 | -4.0856 |
| Uckfield | town | 50.9710 | 0.0963 |
| Uddingston | town | 55.8190 | -4.0822 |
| Ullapool | town | 57.8958 | -5.1602 |
| Ulverston | town | 54.1959 | -3.0963 |
| Uppingham | town | 52.5887 | -0.7234 |
| Upton-upon-Severn | town | 52.0611 | -2.2151 |
| Urmston | town | 53.4454 | -2.3525 |
| Usk | town | 51.7045 | -2.9026 |
| Uttoxeter | town | 52.8980 | -1.8649 |
| Uxbridge | town | 51.5450 | -0.4817 |
| Ventnor | town | 50.5950 | -1.2030 |
| Verwood | town | 50.8801 | -1.8752 |
| Viewpark | town | 55.8260 | -4.0606 |
| Wadebridge | town | 50.5171 | -4.8340 |
| Wainfleet All Saints | town | 53.1075 | 0.2369 |
| Walkden | town | 53.5242 | -2.3984 |
| Wallasey | town | 53.4241 | -3.0394 |
| Wallingford | town | 51.5983 | -1.1251 |
| Wallsend | town | 54.9912 | -1.5342 |
| Walsall | town | 52.5848 | -1.9823 |
| Waltham Cross | town | 51.6858 | -0.0330 |
| Walthamstow | town | 51.5845 | -0.0188 |
| Walton-on-Thames | town | 51.3857 | -0.4198 |
| Walton-on-the-Naze | town | 51.8484 | 1.2726 |
| Wantage | town | 51.5886 | -1.4265 |
| Ware | town | 51.8109 | -0.0312 |
| Wareham | town | 50.6869 | -2.1098 |
| Warley | town | 52.4811 | -1.9903 |
| Warlingham | town | 51.3096 | -0.0557 |
| Warminster | town | 51.2054 | -2.1832 |
| Warrenpoint | town | 54.1000 | -6.2513 |
| Warrington | town | 53.3899 | -2.5943 |
| Warwick | town | 52.2821 | -1.5906 |
| Washington | town | 54.8986 | -1.5288 |
| Watchet | town | 51.1799 | -3.3306 |
| Waterlooville | town | 50.8798 | -1.0315 |
| Watford | town | 51.6554 | -0.3957 |
| Wath upon Dearne | town | 53.5025 | -1.3451 |
| Watlington | town | 51.6452 | -1.0044 |
| Watton | town | 52.5699 | 0.8254 |
| Wednesbury | town | 52.5522 | -2.0224 |
| Wednesfield | town | 52.5998 | -2.0813 |
| Wellesbourne | town | 52.1948 | -1.5911 |
| Wellingborough | town | 52.3019 | -0.6937 |
| Wellington | town | 50.9784 | -3.2275 |
| Wellington | town | 52.7000 | -2.5177 |
| Wells-next-the-Sea | town | 52.9550 | 0.8515 |
| Welshpool | town | 52.6601 | -3.1474 |
| Welwyn Garden City | town | 51.8020 | -0.2087 |
| Wem | town | 52.8556 | -2.7241 |
| Wembley | town | 51.5532 | -0.2958 |
| Wendover | town | 51.7677 | -0.7443 |
| West Bridgford | town | 52.9311 | -1.1257 |
| West Bromwich | town | 52.5187 | -1.9923 |
| West Kilbride | town | 55.6948 | -4.8573 |
| West Kirby | town | 53.3733 | -3.1866 |
| West Malling | town | 51.2954 | 0.4095 |
| West Mersea | town | 51.7770 | 0.9174 |
| Westbury | town | 51.2611 | -2.1837 |
| Westerham | town | 51.2671 | 0.0706 |
| Westgate-on-Sea | town | 51.3816 | 1.3372 |
| Westhill | town | 57.1536 | -2.2799 |
| Westhoughton | town | 53.5502 | -2.5226 |
| Weston-super-Mare | town | 51.3472 | -2.9779 |
| Wetherby | town | 53.9284 | -1.3867 |
| Weybridge | town | 51.3727 | -0.4549 |
| Weymouth | town | 50.6096 | -2.4543 |
| Whaley Bridge | town | 53.3300 | -1.9834 |
| Whickham | town | 54.9459 | -1.6762 |
| Whiston | town | 53.4169 | -2.7906 |
| Whitburn | town | 55.8668 | -3.6849 |
| Whitby | town | 54.4866 | -0.6136 |
| Whitchurch | town | 51.2299 | -1.3384 |
| Whitchurch | town | 52.9693 | -2.6839 |
| Whitefield | town | 53.5534 | -2.2969 |
| Whitehaven | town | 54.5474 | -3.5885 |
| Whitland | town | 51.8193 | -4.6145 |
| Whitley Bay | town | 55.0422 | -1.4454 |
| Whitstable | town | 51.3606 | 1.0241 |
| Whittlesey | town | 52.5550 | -0.1226 |
| Whitworth | town | 53.6644 | -2.1734 |
| Wick | town | 58.4425 | -3.0916 |
| Wickford | town | 51.6114 | 0.5244 |
| Widnes | town | 53.3647 | -2.7283 |
| Wigan | town | 53.5462 | -2.6319 |
| Wigston | town | 52.5863 | -1.1059 |
| Wigton | town | 54.8247 | -3.1611 |
| Wigtown | town | 54.8687 | -4.4416 |
| Willenhall | town | 52.5848 | -2.0535 |
| Willesden | town | 51.5466 | -0.2359 |
| Wilmslow | town | 53.3261 | -2.2327 |
| Wilton | town | 51.0805 | -1.8607 |
| Wimbledon | town | 51.4215 | -0.2064 |
| Wimborne Minster | town | 50.7995 | -1.9873 |
| Wincanton | town | 51.0560 | -2.4112 |
| Winchburgh | town | 55.9602 | -3.4664 |
| Winchcombe | town | 51.9530 | -1.9655 |
| Winchelsea | town | 50.9244 | 0.7086 |
| Windermere | town | 54.3795 | -2.9062 |
| Windsor | town | 51.4800 | -0.6126 |
| Winsford | town | 53.1921 | -2.5313 |
| Winslow | town | 51.9421 | -0.8817 |
| Winterton | town | 53.6549 | -0.5980 |
| Wirksworth | town | 53.0822 | -1.5732 |
| Wisbech | town | 52.6652 | 0.1607 |
| Wishaw | town | 55.7743 | -3.9184 |
| Witham | town | 51.8001 | 0.6398 |
| Withernsea | town | 53.7292 | 0.0333 |
| Witney | town | 51.7839 | -1.4853 |
| Wiveliscombe | town | 51.0421 | -3.3100 |
| Wivenhoe | town | 51.8555 | 0.9592 |
| Woburn Sands | town | 52.0120 | -0.6473 |
| Woking | town | 51.3202 | -0.5565 |
| Wokingham | town | 51.4120 | -0.8324 |
| Wolsingham | town | 54.7301 | -1.8835 |
| Wolverton | town | 52.0609 | -0.8119 |
| Wombwell | town | 53.5210 | -1.4033 |
| Wood Green | town | 51.5972 | -0.1100 |
| Woodbridge | town | 52.0941 | 1.3199 |
| Woodhall Spa | town | 53.1519 | -0.2180 |
| Woodley | town | 51.4530 | -0.9047 |
| Woodstock | town | 51.8475 | -1.3545 |
| Wooler | town | 55.5459 | -2.0148 |
| Woolwich | town | 51.4827 | 0.0623 |
| Workington | town | 54.6434 | -3.5454 |
| Worksop | town | 53.3042 | -1.1246 |
| Worsley | town | 53.4999 | -2.3784 |
| Worthing | town | 50.8115 | -0.3700 |
| Wotton-under-Edge | town | 51.6378 | -2.3523 |
| Wragby | town | 53.2870 | -0.3035 |
| Wymondham | town | 52.5765 | 1.1179 |
| Wythenshawe | town | 53.3804 | -2.2632 |
| Y Bala | town | 52.9112 | -3.5995 |
| Yarm | town | 54.5091 | -1.3543 |
| Yarmouth | town | 50.7055 | -1.4986 |
| Yate | town | 51.5403 | -2.4134 |
| Yateley | town | 51.3402 | -0.8286 |
| Yaxley | town | 52.5189 | -0.2530 |
| Yeadon | town | 53.8637 | -1.6851 |
| Yeovil | town | 50.9421 | -2.6319 |
| Ystrad Mynach | town | 51.6418 | -3.2374 |
| Ystradgynlais | town | 51.7773 | -3.7585 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
