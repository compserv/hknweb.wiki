In Django, we work with tables that hold user and website data. Designing them is an art, but hopefully, these resources help you get started on knowing not only what happens in the background, but also good tables design.

Videos are sourced from Summer 2020 Data 100 

## SQL (Important)
* Lecture 4 - SQL (http://www.ds100.org/su20/lecture/lec4/)
    * Please look at videos: 4.2 to 4.5, 4.7 (for 4.7, start from 3:23 to end)
    * All the other videos are sort of out of scope for the needs of CompServ (theory stuff or stuff we most likely won’t use), but you are free to watch them (they are short luckily)
    * What to look for:
        * Conceptual idea of Tables (Relational Databases, Joining, NULL, and Subtables)
        * SQL understanding would be nice, but not required (but do note that Django (and Ruby on Rails) uses a SQL backend), and many SQL syntaxes exist on both Django and Ruby on Rails

### Finger Exercises on SQL and Tables
**Concentrate on**: Table Operation Concepts (less on the SQL)
* Discussion 3 - SQL: https://drive.google.com/file/d/1H7zPElLi42BzrPsKNlDb6RRNr3gtSmSg/view?usp=sharing
    * Solutions: https://drive.google.com/file/d/1bGO-MbV7iC5g4i2qsJEk0hmi3fEjJdji/view?usp=sharing


## Multidimensional Data Model (Highly Recommended)
* Lecture 25.2 - Big Data: Multidimensional Data Model
    * Lecture 25 link: http://www.ds100.org/su20/lecture/lec25/
        * ONLY 25.2!
        * Other videos are **out of scope ENTIRELY** for the needs of CompServ
    * Note the fact that we have Multiple Tables to relate certain information
    * If you are going to make potentially redundant info, like common identification, use another model

## Tools for Database Management
* PlantUML
    * Can make a link to different PlantUML cells to create flow charts / database relation diagrams
    * [Link here to a Coursey Survey PlantUML][cousesurvey-plantuml-example] (example only, potentially outdated)

[cousesurvey-plantuml-example]: http://www.plantuml.com/plantuml/uml/fLPVRzis47_dfpXuBwrHOSsmjQYH10tI10Yw3LlITuCMppPH_b79KsB3o7UVJc8fMLNWONk9nVjplxlVtP7v64a6ggqHMwqGIXrAWo9-rQwIGLemsY7jAmGVQEk584q6uThN8IB4EZpYFeAI95UI1UKMhHG2NMEtXzbD-pi36I693kBA6B1UeMbaEqAdWBOwGklVsOkY4FCoe2HKIqcmO00aRL7CwqfDY9-5g6JvLMuGPbUbL6Xr2SPlT2HTnXaSSaOFQ34IXZQdYBPHpVSeGnCjKj1k8m9-gtL0TV4brDWfbn5BqjwzPFJSLzmnSuz6iaEBSYnYm8x476okC9P1LySGyvBzsEmFwVO5-O9_uKdJ5bhL12xZ9INZT5zBhN9KEF_hywMuhYDv2njq69XDkFiavf-mae4iEcPsS3Y_RJou8wdfVqhBIPq_j04lUtbjLnY6cfkTj9N11RmwUtVr1ixUVU2_xz--WLy-_5gS_VRszR22EnSfr2NvhZSw7xcI_ZIiPheG7PTLq8-IECsLzmQb4mhNiZPqCGZKZhLsS9vqtxsQabGk_rLyFTc1FjkMcxKEaPPEsc5RhLRAu5XgvDXoF11jn4gNL0SMtbcvmLkDHdMAhNTDqCHsSe6VePL3agzRypbQgSq0vmbNbToCaFnwhSlJu-WyOUpFjpx0gjavNk1EjVPXGCkmjVqqjQtjsUNM9Ygcjq-kLk5VRztHRfT78ZWCzYaDx3bFzkKOCIQFnYuxZonFm3zWcNU_dDBqoMI4nSWoGGu7FvwOGtZKSd2yzmP76NDnRGBTw4_JcZVboFRY0cQ_trpF-X1fq4xtPf2XT0euBwPcbEhnaiEYL_TSJ9Evc2OvUmMElcXnisohbKANhWSER7aQ-sAUHPz_JZXqQQPRBKNqQvXzkPf17Hk_9cc5ExPjjWFrni5dx5upzkMbFxLcZColKg6AmwWkCNf71YOYZNOHVlJgbwrJzoIBOyjEFSdbA4Y67RMmg5yCa54Jp7XEMtSpLXm_x0_jVnkJpthITOzwPtRuR_CoccFkdQljCbAjq17le7OqlZC2nigxYCicigDfc___AWrswkyQOxvZlgK3b_pz-zGhEGnsBwcnwaQy_UH0YSK59DOdsSbmZLrAwMKU-zm8T_JInS6tm2C6GZL1qwqqaUcMReDBAtSTqrdzll5E5InWRRoa7s-bL5UX_9Ch3gbWaRoUYw0tMoeofO9TfiSbcLv2YlZJoZG87z6fsff_0000