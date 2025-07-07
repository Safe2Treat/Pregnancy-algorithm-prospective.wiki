Welcome to the Pregnancy-algorithm-prospective wiki!

We have provided an incredibly detailed overview of this projects in the User Guide. The User Guide details how and why we implemented specific steps to arrive at a cohort of pregnancies in MarketScan claims data.

[Algorithm Documentation - User Guide.pdf](https://github.com/user-attachments/files/21109291/Algorithm.Documentation.-.User.Guide.pdf)

However, the dataset of pregnancies returned at the end of the User Guide is subject to some clear measurement errors: some pregnancies are over 43 weeks of gestation, some have their indexing prenatal encounters before 4 weeks of gestation (before we would expect a pregnancy test to accurately capture pregnancy), and some overlap. We then implemented a series of data cleaning steps to revise that pregnancy dataset. These are described in the Word document below.

[Cleaning Derived Pregnancies.pdf](https://github.com/user-attachments/files/21109293/Cleaning.Derived.Pregnancies.pdf)

