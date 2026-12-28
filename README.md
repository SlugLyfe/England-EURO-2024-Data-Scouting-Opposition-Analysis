# England EURO 2024 Data Scouting Opposition Analysis

A Data Driven opposition scouting report on England at UEFA EURO 2024, and all the code behind it. I use StatsBomb's free open data (events, 360 frames and lineups) for the 51 matches to find England's strengths and weaknesses, assess potential ways to address them, and turn those into five prioritised recommendations.

**Start here: the report, the write-up and the code**

- [The report (PDF)](final_report/england_report.pdf), or the [HTML version](final_report/england_report.html) (download it and open it in a browser)
- [The process write-up (PDF)](final_report/process_write_up.pdf): how I approached the problem, and the decisions I made
- [The notebook](reproducible_work/england_opposition_analysis.ipynb): every step, from the raw data to the finished report

## How the analysis is organised

The notebook follows the four questions in the report.

| Sections | Question | What I do |
|---|---|---|
| 1 | | Load and check the data |
| 2 to 5 | **WHAT** are England's strengths and weaknesses? | xG, good chances by how the attack began, final third and box entries, set-piece chances |
| 6 and 7 | **WHERE** on the field are they? | My Expected Possession Value (EPV) model, then maps of high-value actions and pressure against the average team |
| 8 | **WHY** do these differences happen, and **WHO** is involved? | Playing style, team shapes, marking and pressing in the key zones, free kicks |
| 9 | **HOW** can we respond? | The 23 images behind the recommendations, in the order of the report |
| 10 | | Compare the images with my final report, and reproduce the report from them |

## What's in this repository

| Folder or file | What it holds |
|---|---|
| `final_report/` | The finished report and the process write-up (each as PDF and HTML), and the report's images |
| `reproducible_work/england_opposition_analysis.ipynb` | All the code, in one notebook, with its results showing |
| `reproducible_work/report/` | The report's text (R Markdown) and styling, and the images the notebook makes |
| `reproducible_work/outputs/tables/` | My saved results: the EPV model's action values and test scores, and the team tables |
| `reproducible_work/outputs/figures/` | The other charts and maps I made along the way |
| `reproducible_work/fonts/` | The Inter font used in the images |
| `requirements.txt` | The Python packages and versions, which the notebook installs |

<details>
<summary><b>Every file, folder by folder</b> (click to open)</summary>

Files marked * are not in the repository. The notebook downloads or makes them when it runs.

```
england_opposition_analysis/
├── final_report/                                                   the finished versions
│   ├── england_report.pdf                                          the report
│   ├── england_report.html                                         the report, as a web page
│   ├── process_write_up.pdf                                        the process write-up
│   ├── process_write_up.html                                       the process write-up, as a web page
│   └── images/                                                     the 23 images in the report, in order
│       ├── pizza_england.png                                       England's quality and style, as a pizza chart
│       ├── both_shapes.png                                         England's 4-2-3-1 and 3-4-3, in and out of possession
│       ├── chances_created_table.png                               good chances created per 90, by type
│       ├── chances_conceded_table.png                              good chances conceded per 90, by type
│       ├── chance_progression.png                                  Priority One: from final third entry to box entry to good chance
│       ├── conversion_by_opponent.png                              Priority One: box entries turned into good chances, by opponent
│       ├── danger_zone_map.png                                     Priority Two: the zone where England's high-value actions cluster
│       ├── danger_zone_by_opponent.png                             Priority Two: England's path through the zone, by opponent
│       ├── spain_serbia_entries.png                                Priority Two: how Spain and Serbia limited England's entries
│       ├── spain_possession.png                                    Priority Two: possession and defensive aggression, Spain v England
│       ├── serbia_pressure.png                                     Priority Two: where Serbia pressed England before the final third
│       ├── serbia_maps_in_a_row.png                                Priority Two: high-value actions and pressure, Serbia and the other six games
│       ├── marking_table_report.png                                Priority Two: how close defenders were in the zone, by opponent
│       ├── slovenia_marking.png                                    Priority Two: how tightly England's players in the zone were marked
│       ├── set_piece_created.png                                   Priority Three: set-piece good chances created
│       ├── attacking_free_kicks.png                                Priority Three: England's attacking free kicks
│       ├── fouls_won_map.png                                       Priority Three: fouls England won in the opposition half
│       ├── kane_free_kicks.png                                     Priority Three: good chances from free kicks, and Kane's part in them
│       ├── shaw_zone_conceded.png                                  Priority Four: high-value actions conceded, Spain and the other six games
│       ├── spain_v_own_average.png                                 Priority Four: Spain's actions against England and in their other games
│       ├── shaw_map.png                                            Priority Four: Shaw's defensive actions against Spain
│       ├── counter_zones.png                                       Priority Five: England's direct counters, with zones 1, 2 and 3
│       └── counter_regains.png                                     Priority Five: where England won the ball, and who made the high-value actions
├── reproducible_work/                                              the code, and everything it uses and makes
│   ├── england_opposition_analysis.ipynb                           all the code
│   ├── report/                                                     what the report is built from
│   │   ├── england_report.Rmd                                      the report's text
│   │   ├── style.css                                               the report's styling
│   │   ├── england_report.html                                     * the reproduced report (optional)
│   │   └── images/                                                 the same 23 images, with the same names, as the notebook makes them
│   ├── outputs/                                                    my saved results
│   │   ├── tables/
│   │   │   ├── pv_action_values.parquet                            the EPV value of every action (used when the switch is False)
│   │   │   ├── pv_cv_summary.csv                                   the model's test scores, averaged (used when the switch is False)
│   │   │   ├── pv_cv_results.csv                                   the test scores of every model I tried, on each group of matches
│   │   │   ├── pv_held_out_predictions.parquet                     the model's predictions for matches it had not seen
│   │   │   ├── pv_player_table.csv                                 EPV totals for each player
│   │   │   ├── xg_percentiles.csv                                  xG at each percentile
│   │   │   ├── good_chances_created_by_team.csv                    good chances created by all 24 teams, by type
│   │   │   ├── good_chances_conceded_by_team.csv                   the same, conceded
│   │   │   ├── entries_funnel_created_by_team.csv                  final third entries, box entries and good chances, all 24 teams
│   │   │   ├── entries_funnel_conceded_by_team.csv                 the same, conceded
│   │   │   └── team_style.csv                                      possession, counters, pressing and line height, all 24 teams
│   │   └── figures/                                                the other charts and maps I made along the way
│   │       ├── xg_percentiles.png                                  how big a chance is at each percentile of xG
│   │       ├── xg_table_per_team.png                               xG for, against and difference: England, median and top quartile
│   │       ├── xg_table_england.png                                the England row of that table
│   │       ├── england_xg_by_game.png                              England's xG in each game
│   │       ├── chances_created_table.png                           good chances created: England, median and top quartile
│   │       ├── chances_created_england.png                         the England row of that table
│   │       ├── chances_conceded_table.png                          good chances conceded: England, median and top quartile
│   │       ├── chances_conceded_england.png                        the England row of that table
│   │       ├── england_chances_by_game.png                         England's good chances in each game, by type
│   │       ├── entries_funnel_created_england.png                  England's final third entries, box entries and good chances
│   │       ├── entries_funnel_conceded_england.png                 the same, for England's opponents
│   │       ├── set_piece_breakdown_england.png                     good chances by type of set piece
│   │       ├── set_piece_rows_attacking_fk.png                     England's attacking free kicks against the other teams
│   │       ├── set_piece_rows_defending.png                        England's set-piece defending against the other teams
│   │       ├── fouls_won_bellingham_saka.png                       fouls won in the opponent's half
│   │       ├── kane_set_piece_shooting.png                         Kane's shooting from set pieces
│   │       ├── england_fk_map_won_by.png                           England's free kicks in the opponent's half, and who won them
│   │       ├── england_fk_game_by_game.png                         England's free kicks into the box, in each game
│   │       ├── high_value_controlled_overall.png                   England's high-value actions, controlled possession, whole tournament
│   │       ├── high_value_controlled_game_by_game.png              England's high-value actions, controlled possession, each game
│   │       ├── high_value_counter_overall.png                      England's high-value actions, direct counters, whole tournament
│   │       ├── high_value_counter_game_by_game.png                 England's high-value actions, direct counters, each game
│   │       ├── pressure_faced_controlled_overall.png               pressure England faced, controlled possession, whole tournament
│   │       ├── pressure_faced_controlled_game_by_game.png          pressure England faced, controlled possession, each game
│   │       ├── pressure_faced_counter_overall.png                  pressure England faced, direct counters, whole tournament
│   │       ├── pressure_faced_counter_game_by_game.png             pressure England faced, direct counters, each game
│   │       ├── comparison_attacking_controlled_overall.png         those two maps side by side, controlled possession, whole tournament
│   │       ├── comparison_attacking_controlled_game_by_game.png    those two maps side by side, controlled possession, each game
│   │       ├── comparison_attacking_counter_overall.png            those two maps side by side, direct counters, whole tournament
│   │       ├── comparison_attacking_counter_game_by_game.png       those two maps side by side, direct counters, each game
│   │       ├── high_value_conceded_controlled_overall.png          high-value actions England conceded, controlled possession, whole tournament
│   │       ├── high_value_conceded_controlled_game_by_game.png     high-value actions England conceded, controlled possession, each game
│   │       ├── high_value_conceded_counter_overall.png             high-value actions England conceded, direct counters, whole tournament
│   │       ├── high_value_conceded_counter_game_by_game.png        high-value actions England conceded, direct counters, each game
│   │       ├── pressure_applied_controlled_overall.png             pressure England applied, controlled possession, whole tournament
│   │       ├── pressure_applied_controlled_game_by_game.png        pressure England applied, controlled possession, each game
│   │       ├── pressure_applied_counter_overall.png                pressure England applied, direct counters, whole tournament
│   │       ├── pressure_applied_counter_game_by_game.png           pressure England applied, direct counters, each game
│   │       ├── comparison_defending_controlled_overall.png         those two maps side by side, controlled possession, whole tournament
│   │       ├── comparison_defending_controlled_game_by_game.png    those two maps side by side, controlled possession, each game
│   │       ├── comparison_defending_counter_overall.png            those two maps side by side, direct counters, whole tournament
│   │       └── comparison_defending_counter_game_by_game.png       those two maps side by side, direct counters, each game
│   ├── fonts/                                                      the font used in the images
│   │   ├── Inter-Regular.otf
│   │   ├── Inter-Bold.otf
│   │   ├── Inter-ExtraBold.otf
│   │   └── LICENSE.txt                                             the font's licence
│   └── data/                                                       * everything in this folder is downloaded or made by the notebook
│       ├── raw/                                                    * the StatsBomb data, as downloaded
│       │   ├── match_list/matches.csv                              * the 51 matches
│       │   ├── events/                                             * one file per match (51)
│       │   ├── frames/                                             * 360 frames, one file per match (51)
│       │   └── lineups/                                            * one file per match (51)
│       ├── info/                                                   * a summary of every column: data type, missing and unique values
│       │   ├── matches_info.csv                                    *
│       │   ├── events_info.csv                                     *
│       │   ├── frames_info.csv                                     *
│       │   └── lineups_info.csv                                    *
│       └── processed/                                              * tables I build from the raw data
│           ├── team_match_xg.csv                                   * xG for each team in each match
│           ├── team_xg_summary.csv                                 * xG for each team over the tournament
│           ├── good_chances.csv                                    * every good chance, and how it began
│           └── possession_entries.csv                              * every possession that reached the final third or the box
├── .gitignore                                                      tells Git which files not to store
├── README.md                                                       this page
└── requirements.txt                                                the Python packages to install, with versions
```

</details>

**What is already here, and what gets downloaded**

- **Already here:** everything in the table above. You can read the report and the notebook without running any code.
- **Downloaded on the first run:** the StatsBomb data (match list, events, 360 frames and lineups). It is free and needs no account. The notebook saves it in `reproducible_work/data/` (about 90 MB), so later runs don't download it again.
- **Made by the notebook:** a summary CSV describing every column of each dataset (in `reproducible_work/data/info/`), the tables and charts, the report's 23 images, and, if you set it up, the reproduced report.

## Running it

**What you need**

- **Python 3.12, 3.13 or 3.14.** Anaconda's Python works too, if it is one of these versions. If you don't have one, install [Python 3.13.17](https://www.python.org/downloads/release/python-31317/) (the **macOS installer** or the **Windows installer (64-bit)**, near the bottom of that page). On a Mac, you need macOS 12 or later. On Windows, you need the 64-bit version, not 32-bit or ARM64.
- **Any app that runs notebooks**, such as VS Code (with its Python and Jupyter extensions), PyCharm or JupyterLab.
- **`ipykernel`**, the small package that connects a notebook app to Python. Anaconda and Jupyter already include it. VS Code offers to install it, or tells you how.
- **Internet** for the first run, and whenever `FROM_SCRATCH` (step 4) is `True`. You also need about 6 GB of free memory.
- **R, its `rmarkdown` package and Pandoc**, only if you also want to reproduce the report (see below).

You don't need to install any other Python packages. The first cell of the notebook installs the rest.

**Steps**

1. **Download the project.** On GitHub, choose **Code**, then **Download ZIP**, and unzip it. The notebook needs the files around it, so it can't run from its GitHub page or on its own.
2. **Open the notebook** in your app: `reproducible_work/england_opposition_analysis.ipynb`.
3. **Choose a Python** if your app asks for one (it may call it a kernel). Choose Python 3.12, 3.13 or 3.14. If the app offers to install `ipykernel`, say yes. If it shows an error instead, see just below these steps.
4. **Choose a version** by setting `FROM_SCRATCH` to `False` or `True` in the second cell of code.
5. **Choose Run All.** In JupyterLab, it is **Run All Cells** in the **Run** menu.

**If your app says `requires the ipykernel package`** after you choose Run All, install `ipykernel` with one command, then choose **Run All** again with the same Python:

- **Mac with Homebrew's Python** (the message mentions `/opt/homebrew`), in **Terminal** (change the number if you chose Python 3.12 or 3.14):

  ```
  /opt/homebrew/bin/python3.13 -m pip install --user --break-system-packages ipykernel
  ```

- **Windows with Python from python.org**, in **PowerShell** (change the number if you chose Python 3.12 or 3.14):

  ```
  py -3.13 -m pip install --user ipykernel
  ```

| | `False` (default) | `True` |
|---|---|---|
| **StatsBomb data** | Downloaded only if it isn't saved yet | Downloaded again |
| **EPV model** | Loads my saved action values | Trained and tested again, with the same settings |
| **Images, and the report if you set it up below** | Made again | Made again |
| **Time** | About 4 minutes, or 12 the first time | About 20 minutes |

Both versions use the same EPV model settings, which I chose before turning round the 6% of 360 frames stored from the other team's view. I kept them because choosing the settings again made almost no difference to accuracy, and keeping them fixed means that training from scratch gives exactly the action values used in my report (section 6.8 of the notebook explains this).

The first cell installs the packages in a separate folder, called `.england-euro-2024`, in your home folder, so the packages you already have don't change. This adds a few minutes the first time. The notebook then makes all the images, and compares them with the ones in my final report. If you have also done the steps in "How to Reproduce the Report", it then reproduces the report.

The times are from a computer with 4 processor cores.

### How to Reproduce the Report

The notebook can also put its images into the full report. This needs R and Pandoc, which the setup above doesn't install. Without them, the notebook skips this last step, and everything else still works.

1. Install [R](https://cran.r-project.org/).
2. Open R, and run `install.packages("rmarkdown")`.
3. Install [Pandoc](https://pandoc.org/installing.html), unless you have RStudio on a Mac or Windows, which includes it.
4. Close and reopen your notebook app, then choose **Run All** again.

The reproduced report is saved as `reproducible_work/report/england_report.html`. Running the notebook again replaces it and the images, so you never get extra copies. My submitted report in `final_report/` is never changed.

### If something goes wrong

| What you see | What to do |
|---|---|
| `This notebook needs Python 3.12, 3.13 or 3.14` | Choose one of these versions of Python in your app, then **Run All** again. |
| `The packages couldn't be installed` | Check your internet connection, then **Run All** again. |
| `Now restart the kernel` | Press **Restart** at the top of the notebook, then **Run All** again. |
| `I can't find the rest of the project` | Open the notebook from inside the unzipped project folder. |
| No Python to choose from | Install Python 3.13 (see "What you need"), then fully quit the app and open it again. |
| `The report wasn't built` | All the images were still made. See "How to Reproduce the Report" above. |

## Data and credits

The data is [StatsBomb Open Data](https://github.com/statsbomb/open-data), loaded with `statsbombpy`. The Inter font is by The Inter Project Authors, under the SIL Open Font License.
