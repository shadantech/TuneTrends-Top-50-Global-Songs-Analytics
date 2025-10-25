<!-- / DEFINE MEASURES for 'Top-50-World' -->
<!-- // ================================ -->
DEFINE

MEASURE 'Top-50-World'[Total Songs] =
COUNTROWS('Top-50-World')

MEASURE 'Top-50-World'[Distinct Artists] =
DISTINCTCOUNT('Top-50-World'[artist])

MEASURE 'Top-50-World'[Average Popularity] =
AVERAGE('Top-50-World'[popularity])

MEASURE 'Top-50-World'[Max Popularity] =
MAX('Top-50-World'[popularity])

MEASURE 'Top-50-World'[Min Popularity] =
MIN('Top-50-World'[popularity])

MEASURE 'Top-50-World'[Average Duration (Minutes)] =
AVERAGE('Top-50-World'[duration_ms]) / 60000

MEASURE 'Top-50-World'[Total Tracks (Sum)] =
SUM('Top-50-World'[total_tracks])

MEASURE 'Top-50-World'[Average Total Tracks per Album] =
AVERAGE('Top-50-World'[total_tracks])

MEASURE 'Top-50-World'[Explicit Songs Count] =
CALCULATE(
    COUNTROWS('Top-50-World'),
    'Top-50-World'[is_explicit] = TRUE()
)

MEASURE 'Top-50-World'[Non-Explicit Songs Count] =
CALCULATE(
    COUNTROWS('Top-50-World'),
    'Top-50-World'[is_explicit] = FALSE()
)

MEASURE 'Top-50-World'[Explicit Song %] =
DIVIDE(
    [Explicit Songs Count],
    [Total Songs],
    0
)

MEASURE 'Top-50-World'[Average Position] =
AVERAGE('Top-50-World'[position])

MEASURE 'Top-50-World'[Top 10 Songs Count] =
CALCULATE(
    COUNTROWS('Top-50-World'),
    'Top-50-World'[position] <= 10
)

MEASURE 'Top-50-World'[Top 10 %] =
DIVIDE([Top 10 Songs Count], [Total Songs], 0)

MEASURE 'Top-50-World'[Avg Popularity (Explicit)] =
CALCULATE(
    AVERAGE('Top-50-World'[popularity]),
    'Top-50-World'[is_explicit] = TRUE()
)

MEASURE 'Top-50-World'[Avg Popularity (Non-Explicit)] =
CALCULATE(
    AVERAGE('Top-50-World'[popularity]),
    'Top-50-World'[is_explicit] = FALSE()
)

// ✅ FIXED MEASURES
MEASURE 'Top-50-World'[Latest Release Year] =
MAXX(
    'Top-50-World',
    YEAR('Top-50-World'[release_date])
)

MEASURE 'Top-50-World'[Oldest Release Year] =
MINX(
    'Top-50-World',
    YEAR('Top-50-World'[release_date])
)

MEASURE 'Top-50-World'[Average Song Age (Years)] =
AVERAGEX(
    'Top-50-World',
    DATEDIFF('Top-50-World'[release_date], TODAY(), YEAR)
)

MEASURE 'Top-50-World'[Avg Popularity per Artist] =
AVERAGEX(
    VALUES('Top-50-World'[artist]),
    CALCULATE(AVERAGE('Top-50-World'[popularity]))
)

MEASURE 'Top-50-World'[Songs per Artist] =
AVERAGEX(
    VALUES('Top-50-World'[artist]),
    COUNTROWS('Top-50-World')
)

MEASURE 'Top-50-World'[Most Frequent Artist] =
VAR ArtistTable =
    SUMMARIZE(
        'Top-50-World',
        'Top-50-World'[artist],
        "CountSongs", COUNTROWS('Top-50-World')
    )
VAR MaxCount =
    MAXX(ArtistTable, [CountSongs])
VAR TopArtist =
    FILTER(ArtistTable, [CountSongs] = MaxCount)
RETURN
    CONCATENATEX(TopArtist, 'Top-50-World'[artist], ", ")

MEASURE 'Top-50-World'[Avg Popularity per Album Type] =
AVERAGEX(
    VALUES('Top-50-World'[album_type]),
    CALCULATE(AVERAGE('Top-50-World'[popularity]))
)

// ================================
// FINAL OUTPUT TABLE
// ================================

EVALUATE
SUMMARIZECOLUMNS(
    "Total Songs", [Total Songs],
    "Distinct Artists", [Distinct Artists],
    "Average Popularity", [Average Popularity],
    "Max Popularity", [Max Popularity],
    "Min Popularity", [Min Popularity],
    "Average Duration (Minutes)", [Average Duration (Minutes)],
    "Total Tracks (Sum)", [Total Tracks (Sum)],
    "Average Total Tracks per Album", [Average Total Tracks per Album],
    "Explicit Songs Count", [Explicit Songs Count],
    "Non-Explicit Songs Count", [Non-Explicit Songs Count],
    "Explicit Song %", [Explicit Song %],
    "Average Position", [Average Position],
    "Top 10 Songs Count", [Top 10 Songs Count],
    "Top 10 %", [Top 10 %],
    "Avg Popularity (Explicit)", [Avg Popularity (Explicit)],
    "Avg Popularity (Non-Explicit)", [Avg Popularity (Non-Explicit)],
    "Latest Release Year", [Latest Release Year],
    "Oldest Release Year", [Oldest Release Year],
    "Average Song Age (Years)", [Average Song Age (Years)],
    "Avg Popularity per Artist", [Avg Popularity per Artist],
    "Songs per Artist", [Songs per Artist],
    "Most Frequent Artist", [Most Frequent Artist],
    "Avg Popularity per Album Type", [Avg Popularity per Album Type]
)
