# How Survey Cleaner decides

This page gives the reason for each default rule. The numbers are starting points. If your scale, journal or supervisor has its own rule, use that one.

"Read" means the source itself was read while the rules were written. "Summary" means only the abstract or a description of it was, so check the original before you cite it.

## Who is left out without asking you

**Rule:** people who did not agree to take part, people who answered none of the scored questions, a second response with the same email or ID, and test responses from the survey tool. Nobody else.

**Why:** these are the only cases where the answers cannot be used at all, or would count one person twice. Entries such as "NA", "-" or "Anonymous" in an email or ID column are never treated as the same person. A guess never counts against anyone: if the right answer to an attention check is not in the question itself, nobody is marked for it.

## Someone skipped a question or two

**Rule:** they stay. A score uses the questions they answered, if they answered at least half of them. People who answered less than half of all the scored questions are listed for you, and stay unless you leave them out.

**Why:** Newman advises using all the data you have, and not discarding a person for skipping some items. He says even one answered item can stand for a scale. Survey Cleaner asks for half, which is more careful. Schafer and Graham explain that removing people with blanks is generally only safe when the blanks are random. They find averaging the answered items hard to justify in theory but a reasonable choice when the questions fit together well (alpha above .70). AAPOR's survey standards say to decide in advance what counts as complete. Their example counts under 50% answered as a break-off.

**Limit:** if more than about 10% of your people skipped whole scales, Newman recommends maximum likelihood or multiple imputation. Do that in your analysis software.

- [Newman, 2014](https://doi.org/10.1177/1094428114548590) (read)
- [Schafer and Graham, 2002](https://doi.org/10.1037/1082-989X.7.2.147) (the sections on removing cases and averaging items were read)
- AAPOR Standard Definitions, 2023 (the section on complete and partial interviews was read)

## Someone failed an attention check

**Rule:** they stay and are listed for you. With one check, one failure is enough to be listed. With several, it takes two. You can leave them out with one button, or mark them in the data.

**Why:** one check is weak evidence. Berinsky and colleagues recommend several checks, and showing results at different levels of attention rather than studying only the people who pass. Ward and Meade say most studies need only a few checks, reported clearly. Even a small share of careless answers can change how questions relate to each other (Arias and colleagues).

- [Berinsky, Margolis and Sances, 2014](https://doi.org/10.1111/ajps.12081) (summary)
- [Ward and Meade, 2023](https://doi.org/10.1146/annurev-psych-040422-045007) (summary)
- [Arias and colleagues, 2020](https://doi.org/10.3758/s13428-020-01401-8) (summary)

## Written answers that look copied or random

**Rule:** they are pointed out and kept. You can choose to blank out random typing. "Copied" means two people wrote the same answer of six words or more. "Random" means typing such as "asdfgh", and only the English alphabet is checked.

**Why:** the University of Waterloo's survey unit lists copied and nonsense answers among the signs of fake responses, and advises using several signs together (Read: "Preventing Bots and Fraudulent Data in Web Surveys"). Two honest people can still write the same thing, so you decide.

## Someone was very fast, or gave the same answer throughout

**Rule:** their row numbers are listed for you to check, and they are kept. "Very fast" means under 2 seconds a question.

**Why:** these are hints, not proof. A short survey or a real opinion can look the same. The 2-second mark is used in later work that credits Huang and colleagues.

- [Huang and colleagues, 2012](https://doi.org/10.1007/s10869-011-9231-8) (summary)

## A question that people answered the opposite way

**Rule:** it is turned around for you, and marked so you can check it. This happens only when it clearly runs against the other questions in the same score.

**Why:** scales often include questions worded the other way round, and a score is wrong if they are not flipped. The answers show which ones these are, but only you know the wording you used, so you have the last word.

## You want to keep someone anyway

**Rule:** you can bring back anyone who was left out, one person at a time. People who said no to taking part stay out. Someone who only left the consent question blank can be brought back, if you have their consent another way. The report text says how many exceptions you made.

**Why:** a rule cannot know everything about your study. Readers should still know that an exception was made.

## A number looks unusual

**Rule:** it is pointed out and kept. "Unusual" means more than 3 median absolute deviations from the middle.

**Why:** Van den Broeck and colleagues describe three steps: find it, work out why, then correct, delete or keep it. An impossible value should be fixed. A real but unusual one can stay. Leys and colleagues suggest the median method because one extreme value does not distort it.

- [Van den Broeck and colleagues, 2005](https://doi.org/10.1371/journal.pmed.0020267) (read)
- [Leys and colleagues, 2019](https://doi.org/10.5334/irsp.289) (summary)

## Someone is under 18

**Rule:** they stay and are listed for you. You can change the age or leave them out.

**Why:** the right age depends on what your ethics approval says, and many school surveys are meant for people under 18.

## Showing results before and after

**Rule:** you see the scores, their alpha and their links before and after cleaning. "Before" leaves out only people who may not be used at all: no consent, outside the age range, or a test response.

**Why:** if a result appears only after people are removed, readers should know. The APA's reporting standards ask you to say who was excluded, how much was missing and how you handled it.

- [Appelbaum and colleagues, 2018](https://doi.org/10.1037/amp0000191) (read in part)

## Average or total

**Rule:** scores are averages, except for symptom scales counted in days and yes or no questionnaires, which are totals. You can switch.

If someone skipped a question, the total is their average times the number of questions. The American Psychiatric Association's depression measure, adapted from the PHQ-9, uses the same calculation when 1 or 2 of its 9 answers are missing. (summary)

## A published questionnaire

**Rule:** eight questionnaires are recognised by the wording of their questions: the Workplace Stress Scale, the Minnesota Satisfaction Questionnaire (short form), the Organizational Culture Index, the Perceived Stress Scale (10 questions), PHQ-9, GAD-7, the Rosenberg Self-Esteem Scale and the Satisfaction With Life Scale. Every question has to be there. Their questions are grouped, turned around and added up as their authors do. You can say no.

**Why:** a score made another way cannot be compared with other studies.

**Limit:** the scoring of the Workplace Stress Scale was checked in its [own form](https://stress.org/wp-content/uploads/2024/06/The-Workplace-Stress-Scale-2024.pdf) (read). For the others, the scoring rules here were not checked against the original papers. Compare them with the manual before you publish. Some of these questionnaires need permission from their owners.

## Comparing groups of people

**Rule:** Welch's test is used, and pairs of groups are compared with Welch's t tests and Holm's correction. The classic ANOVA, Levene's test, Shapiro-Wilk and Kruskal-Wallis are shown under "Every test". The size of the difference is given as eta squared, and as Hedges' g for pairs.

**Why:** the classic ANOVA goes wrong when groups are not equally spread, above all when they are not equally large. Delacre and colleagues recommend Welch's test as the standard choice.

**Equal groups:** you can draw the same number of people from each group at random. This is off to start with, because it throws answers away and a different draw can give a different result.

**Limit:** each score is tested at the .05 level. With many scores, one can look different by chance. The report text says how many were tested. A difference between groups does not show what caused it.

- [Delacre and colleagues, 2019](https://doi.org/10.5334/irsp.198) (summary)

## Arranging the clean data

The rows can be put in order by a question: group after group, or by a number such as age. Only the order changes, never an answer or a score. For numbers, groups such as 18 to 22 are added as a column. People without an answer come last. In Excel, each group can also have its own sheet, beside the sheet with everyone.

## Cleaning the next file the same way

This is off until somebody turns it on. Then the choices stay in that browser: the order of answers, the scores, the groups and every Yes or No. Responses and questions are not kept, only a scrambled code of the headings that recognises the same survey. People who were left out by hand are not remembered, because row numbers can mean somebody else in the next file. If the next file has answers that were not there before, the affected scores are worked out afresh, and the Review page says so.

## Pictures

**Rule:** pictures in an Excel file stay beside the right person, unless you say no. Nobody and nothing looks at what they show. Links to uploaded files are kept as links.

**Why:** a picture can be an answer, but it can also show who someone is, so you are asked.

## Rankings and shared points

**Rule:** they are kept as they are and never combined into one score.

**Why:** a person's ranks always add up to the same total, so an average across the options says nothing about that person.

## Answers about people

These four checks look at background questions such as age, gender, city and dates. Each is one Yes/No row, and single answers can be changed inside it. Nobody is left out because of them.

- **Same thing, different words.** Capitals, spaces and punctuation, a few known short forms (M and Male, UK and United Kingdom), and rare typing slips of one letter (two in words of ten letters or more). The first letter and all digits must agree. "Delhi" and "New Delhi" stay apart. A slip is a guess, so look at the list.
- **Impossible values.** Only what cannot be true: an age under 5 or over 110, more than 24 hours in a day, a height outside 50 to 260 cm. If more than 1 in 10 answers break a limit, the limit is taken to be wrong and nothing is said. Unusual values are only pointed out.
- **One format.** Ages, heights (cm), weights (kg), hours, amounts of money and dates (year-month-day), when at least 8 in 10 answers can be read. What is unclear, such as "5.4" for a height, stays as it is. The order of day and month has to be clear from the dates themselves. Different currencies are never mixed.
- **Contradictions.** "No" followed by details that only a "Yes" would have, an age that does not match the year of birth, and more years of work than the age allows. People are kept. A column can mark them.

## Experiments

- **Conditions.** A column such as "condition" or "group", with 2 to 8 different values, is offered as groups to compare. Columns that only hold the order things were shown in are left out.
- **Several things rated by the same people.** The same questions asked about several things, or one question repeated in a row, are compared within each person: a paired t test for two, and a repeated measures analysis of variance with Greenhouse and Geisser's correction for three or more, with Holm's correction for the pairs.
- **One row for every try.** A file counts as this only if it names the person, with many rows each, and has a column of response times. Averages use correct answers of 200 ms or more, within 3 standard deviations of the person's own average. Practice tries are left out when the file marks them.
- **Not done yet.** Interactions between conditions, right answers for test questions, and joining a questionnaire with a separate experiment file.

## The report

Fixed rules write every sentence, and each one needs a test behind it (.05 level).

- A question is called highest or lowest only if the questions differ at all (repeated measures analysis of variance, Greenhouse and Geisser's correction). Questions that cannot be told apart from it by a paired t test are named with it. If more than two share the place, none is named.
- "Most people chose" is used only when the 95% range of that share is above half.
- Groups are said to differ by the same Welch tests as on the results page. These are not corrected for testing several scores, and the text says so.
- The strongest link is mentioned only if it is .2 or more and still clear after correcting for every pair of scores (Bonferroni). The report always adds that a link does not prove a cause.
- What people ticked, ranked or wrote most is counted, not tested.
- Scores whose questions do not fit together (alpha under .7) are marked.
- Answers given by fewer than three people are shown together as "Other answers".
- Percentages are of the people who answered that question, as they answered it. Reversed questions are not turned around in the charts.
