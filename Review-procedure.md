If there is a pull request, a developer can pull it as long as he can evaluate it professionally.

Acceptance criteria for a review:
-   functional correctness
-   successful build ([Build Action](https://github.com/Squiddrone/Squiddrone/actions))
-   StyleGuide followed ([CodeFactor](https://www.codefactor.io/repository/github/elheck/squiddrone))
-   No Code Issues present ([Codacy](https://www.codacy.com/manual/elheck/Squiddrone?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=elheck/Squiddrone&amp;utm_campaign=Badge_Grade))
-   All unit tests should pass, unless otherwise intended ([Test Action](https://github.com/Squiddrone/Squiddrone/actions))
-   Code Coverage higher or same as before ([CodeCov](https://codecov.io/gh/elheck/squiddrone)))

If all criteria of the review are fulfilled, the pull request must be set to approved. Mergify then takes over the merge into the **dev** branch.