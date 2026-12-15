# Prototypes: active-learning tools for an evolution course

Browser-only prototypes built for a third-year undergraduate evolution course at the University of British Columbia. The pages link to each other through a menu at the top.

| Page | What it is |
|---|---|
| `index.html`, **Find your sticking points** | Adaptive practice that diagnoses misconceptions in social evolution (described below). |
| `write.html`, **Write a question** | Students write a multiple-choice question whose wrong answers each target a misunderstanding, then compare their reasoning with the course's account of it. |
| `fisher.html`, **Fisher's proof of many loci** | A simulation of Fisher's (1918) argument: many loci plus environmental noise give a normal distribution, and the split into additive genetic and environmental variance predicts the parent–offspring resemblance. |
| `game.html`, **Game theory: the Axelrod tournament** | A replay of Axelrod's (1980) first tournament with sticklebacks inspecting a pike (after Milinski 1987); a no-code strategy builder with a tit-for-two-tats warm-up; a class tournament from pasted strategy codes, with a racing leaderboard, a head-to-head grid and re-ranking against subsets of opponents; and evolution, both from the tournament's strategies and from random strategies. |

**Try it:** open `index.html` in a browser. With GitHub Pages enabled, it is also at https://asherleeks.github.io/prototype_adaptive_teaching/.

## Find your sticking points: what it does
- **Adaptive questioning.** Students answer multiple-choice questions on social evolution (*Why be altruistic?*, *Why cooperate?*, *Why be partners?*). Every wrong option is tagged with a specific misconception, such as "for the good of the group" or treating relatedness as the share of the genome.
- **Bayesian updating.** After each answer, the page updates the probability that the student holds each misconception, and shows it live on an "evidence board".
- **Question choice.** The first eight questions sample every misconception. After that, each question is the unseen one that is most informative about the misconceptions the page is least sure of. The session stops when the evidence is clear, usually after 12–16 questions.
- **Report.** The report lists likely misconceptions, with the evidence for each, the lecture to revisit, and a revision method matched to the kind of error:
  - a deep intuition: confront it with a prediction that fails;
  - two concepts confused: contrasting cases;
  - a missed reasoning step: faded worked examples;
  - a forgotten fact: spaced retrieval practice.
- **Tailored practice.** "Practise my sticking points" builds a follow-up set aimed at the flagged misconceptions.
- **Answer first.** An optional mode asks students to answer in their own words before the options appear.
- **Demonstration mode.** For reviewers, three simulated students can be watched, with pause, step and speed controls.

## Privacy
Everything runs in the browser. Nothing a student types or chooses is sent anywhere or stored.

## Status
These are prototypes for a teaching-development proposal (2026–27). The sticking-points page has 24 questions on three lectures, adapted from the course's practice materials. The misconception tags, feedback and revision advice are drafts and have not yet been validated with students.

## Author
Asher Leeks, Department of Zoology, University of British Columbia. Drafted with Claude (Anthropic).
