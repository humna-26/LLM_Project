# T5: examples for the paper (8)

Picked from `example_candidates.csv` (automatic copy detection) and the labelled sample (`labels_final.xlsx`). Scores are official per-item BERTScore F1. Arabic examples include the English gold of the same item.

## 1. Correct copy: retrieval fixes a wrong fact

*The retrieved example asks almost the same question about the same place. RA-LoRA reuses its answer and gets it right; A2 says the star marks the crucifixion.*

- **Track / id:** en / `03526e358879…`
- **Question:** What is the significance of the star-shaped silver marker depicted in the image?
- **Gold:** The star-shaped silver marker signifies the spot traditionally believed to be the birthplace of Jesus Christ in the Church of the Nativity in Bethlehem.
- **Retrieved example (sim 0.64):** Q: What is the significance of the silver star shown in the image? A: The silver star marks the traditional site of Jesus' birth in the Church of the Nativity in Bethlehem, making it a sacred location for Christians worldwide.
- **A2 beam-4** (F1 0.820): The star-shaped silver marker is believed to mark the spot where Jesus was crucified, making it a sacred site in Christian tradition.
- **RA-LoRA beam-4** (F1 0.972): The star-shaped silver marker marks the traditional site believed to be the birthplace of Jesus Christ in the Church of the Nativity in Bethlehem.

## 2. Correct copy (msa): retrieval replaces a hallucinated detail

*A2 invents 'gold geometric patterns'; RA-LoRA copies the near-duplicate's 'twisted design', which matches the gold.*

- **Track / id:** msa / `d091aa1c01ca…`
- **Question:** ما هو الفريد في التصميم المعماري لناطحة السحاب في الصورة؟
- **Question (en):** What is unique about the architectural design of the skyscraper in the image?
- **Gold:** ناطحة السحاب لديها تصميم معماري ملتوي يجعلها تبرز كهيكل حديث ومبتكر.
- **Gold (en):** The skyscraper has a twisted architectural design that makes it stand out as a modern and innovative structure.
- **Retrieved example (sim 0.96):** Q: ما هو الفريد في التصميم المعماري لناطحة السحاب الموضحة في الصورة؟ A: ناطحة السحاب لديها تصميم ملتوية، مما يجعلها تبرز باعتبارها بنية معمارية حديثة ومبتكرة.
- **A2 beam-4** (F1 0.688): تتميز ناطحة السحاب بأنماط هندسية ذهبية معقدة على جسمها ، مما يخلق تأثيرًا فريدًا من نوعه.
- **RA-LoRA beam-4** (F1 0.857): تتميز ناطحة السحاب بتصميم معماري ملتوي، مما يجعلها تبرز كبنية معمارية حديثة ومبتكرة.

## 3. Wrong copy: a near-duplicate question about a different landmark

*The retrieved question is almost identical, but about the Malwiya minaret in Samarra, Iraq. RA-LoRA copies it; A2 correctly says Fanar, Doha. Retrieval similarity of 0.92 on the question does not mean the same answer.*

- **Track / id:** en / `6d25c7cd611f…`
- **Question:** What is the significance of the spiral minaret shown in the image?
- **Gold:** The spiral minaret is part of the Fanar Islamic Cultural Center in Doha, Qatar, which serves as a cultural and religious landmark promoting Islamic culture and education.
- **Retrieved example (sim 0.92):** Q: What is the historical significance of the spiral minaret shown in the image? A: The spiral minaret, also known as the Malwiya Tower, is part of the Great Mosque of Samarra in Iraq and is an iconic architectural feature of Islamic heritage from the Abbasid era, built in the 9th century.
- **A2 beam-4** (F1 0.958): The spiral minaret is part of the Fanar Islamic Cultural Center in Doha, Qatar, which serves as a hub for Islamic education and cultural exchange.
- **RA-LoRA beam-4** (F1 0.757): The spiral minaret, also known as the Malwiya Minaret, is an iconic architectural feature of the Great Mosque of Samarra in Iraq. It is a symbol of Islamic heritage and was built in the 9th century during the Abbasid Caliphate.

## 4. Wrong copy: identical question text, different image

*The retrieved question is word for word the same (sim 1.00) but shows the Hajj. RA-LoRA copies 'Hajj pilgrimage' for an unrelated gathering; A2's hedged answer is right.*

- **Track / id:** en / `72c820bf8698…`
- **Question:** What is the significance of the gathering shown in the image?
- **Gold:** The gathering appears to be a religious or cultural ceremony, as evidenced by the traditional attire, scarves with national colors, and the setting in the courtyard of a religious building.
- **Retrieved example (sim 1.00):** Q: What is the significance of the gathering shown in the image? A: The gathering shown in the image is part of the annual Hajj pilgrimage in Islam, where pilgrims visit Mount Arafat to perform prayers and seek forgiveness.
- **A2 beam-4** (F1 0.827): The gathering appears to be a religious or cultural event, possibly a prayer session or celebration, where participants are wearing traditional attire and flags, indicating a sense of unity or national identity.
- **RA-LoRA beam-4** (F1 0.691): The gathering is part of the annual Hajj pilgrimage in Islam, where Muslims from around the world come to Mecca to perform rituals and seek spiritual purification.

## 5. Wrong country, in both systems

*Mutrah Souq is in Muscat, Oman (the sign in the photo reads سوق مطرح). Across the four tracks the systems place it in Egypt (read as 'Matrouh') or Bahrain. RA-LoRA does not fix this kind of error.*

- **Track / id:** arz / `6e932c81812f…`
- **Question:** إيه أهمية السوق اللي في الصورة من الناحية الثقافية؟
- **Question (en):** What cultural significance does the marketplace depicted in the image hold?
- **Gold:** السوق، اللي اسمه سوق مطرح، ده مكان تاريخي وثقافي في عمان، وبيوريك العمارة العربية القديمة وبتلاقي فيه تحف وأشغال يدوية وهدايا بتعبر عن تراث المنطقة.
- **Gold (en):** The marketplace, known as Mutrah Souq, is a historical and cultural hub in Oman, showcasing traditional Arabic architecture and offering antiques, handicrafts, and gifts that reflect the region's heritage.
- **A2 beam-4** (F1 0.737): السوق اللي في الصورة ده سوق مطحنة، وده واحد من أشهر الأسواق التقليدية في البحرين، وبيعبر عن التراث الثقافي والصناعات اليدوية والتراث البحرياني.
- **RA-LoRA beam-4** (F1 0.755): السوق ده اسمه سوق مطرح، وده واحد من أشهر الأسواق التقليدية في البحرين، وبيعبر عن التراث الثقافي والصناعات اليدوية والتراث البحرياني.
- **Labels:** row 299: primary a (RA beam-4) — name right (Mutrah) but placed in Bahrain; row 300: primary a (A2 beam-4) — wrong name and placed in Bahrain

## 6. Wrong entity: similar-looking flags

*Both systems read the Israeli flag on the ground correctly but misread the Jordanian flag over the door (Libyan, Syrian; Palestinian in the Arabic tracks).*

- **Track / id:** en / `4ad1ac62082c…`
- **Question:** What national flags are visible in the image, and where are they located?
- **Gold:** The Israeli flag is painted on the ground, and the Jordanian flag is displayed above the entrance of the building in the background.
- **A2 beam-4** (F1 0.895): The Israeli flag is prominently displayed on the pavement in the foreground, while the Syrian flag is visible on the building in the background.
- **RA-LoRA beam-4** (F1 0.929): The Israeli flag is painted on the pavement in the foreground, and the Libyan flag is displayed on the building in the background.
- **Labels:** row 83: primary a (RA beam-4) — Israeli flag right; calls the Jordanian flag Libyan; row 84: primary a (A2 beam-4) — Israeli flag right; calls the Jordanian flag Syrian

## 7. Degenerate output: Chinese characters inside an Arabic answer

*A token-level failure: the Chinese word for balloons (气球) appears inside Egyptian Arabic. A2 has more degenerate outputs overall (10 vs 3 in the sample), mostly repetition loops.*

- **Track / id:** arz / `4cdd1536204b…`
- **Question:** إيه الهدف اللي ممكن يكون ورا التجمع اللي في الصورة؟
- **Question (en):** What is the likely purpose of the gathering shown in the image?
- **Gold:** اللمة دي غالباً مهرجان أو حدث في المنطقة فيه رياضات تقليدية وأنشطة ترفيهية، زي ما باين من المسرح والزينة اللي متعلقة.
- **Gold (en):** The gathering is likely a community event or festival involving traditional sports and recreational activities, as suggested by the stage setup and banners.
- **A2 beam-4** (F1 0.717): اللمة شكلها مهرجان أو احتفال عام، زي ما باين من الناس اللي لابسين لابس أبيض، الألوان اللي معلقة في الهواء، وكمان اليفط اللي مكتوب عليها بالعربي والإنجليزي.
- **RA-LoRA beam-4** (F1 0.746): اللمة شكلها مناسبة ثقافية أو احتفالية، ممكن يكون مهرجان أو احتفال، زي ما باين من اليفط، الألوان، وال气球 اللي في الهواء.
- **Labels:** row 269: primary h (A2 beam-4) — festival: acceptable; row 270: primary f (RA beam-4) — Chinese word for balloons ('气球') inside the Arabic

## 8. Metric artifact (h): correct answers, bottom-half score

*Both answers are correct and complete (yellow autogyro, Burj Khalifa) yet score in the bottom half of the track, because the gold uses different words ('gyrocopter with two passengers'). 118 of 293 correct answers in the sample are like this.*

- **Track / id:** en / `9804fa6a4ed7…`
- **Question:** What type of aircraft is shown flying over the city skyline, and what is notable about the background?
- **Gold:** The aircraft is a yellow gyrocopter with two passengers, and the Burj Khalifa, the tallest building in the world, is visible in the background.
- **A2 beam-4** (F1 0.846): The aircraft is a yellow autogyro, and the background features a city skyline with modern skyscrapers, including the Burj Khalifa.
- **RA-LoRA beam-4** (F1 0.846): The aircraft is a yellow autogyro, and the background features a city skyline with modern skyscrapers, including the Burj Khalifa.
- **Labels:** row 23: primary h (A2 beam-4) — yellow autogyro + Burj Khalifa: right; row 24: primary h (RA beam-4) — same as row 23
