<script lang="ts">
  type Match = {
    id: number
    p1: string | null
    p2: string | null
    winner: string | null
  }

  type Round = Match[]

  type SelectedParticipant =
    | {
        roundIndex: number
        matchIndex: number
        slot: 'p1' | 'p2'
        name: string
      }
    | null

  let showForm = false
  let newPlayerName = ''
  let players: string[] = []
  let bracket: Round[] = []
  let selectedParticipant: SelectedParticipant = null
  let tournamentEnded = false
  let winnerName: string | null = null
  let showPreviousWinners = false
  let previousWinners: { name: string; wins: number }[] = []

  const getRoundName = (totalRounds: number, roundIndex: number): string => {
    const fromEnd = totalRounds - roundIndex

    if (fromEnd === 1) return 'Final'
    if (fromEnd === 2) return 'Semi final'
    if (fromEnd === 3) return 'Quarter finals'

    return `Round ${roundIndex + 1}`
  }

  const getChampion = (): string | null => {
    if (!bracket.length) return null
    const lastRound = bracket[bracket.length - 1]
    if (!lastRound.length) return null
    const finalMatch = lastRound[0]
    return finalMatch.winner
  }

  const endTournament = () => {
    const champ = getChampion()
    if (!champ) return

    winnerName = champ
    tournamentEnded = true

    if (typeof window !== 'undefined' && window.localStorage) {
      try {
        const KEY = 'lumera_tournament_winners'
        const raw = window.localStorage.getItem(KEY)
        let list: string[] = []

        if (raw) {
          const parsed = JSON.parse(raw)
          if (Array.isArray(parsed)) {
            list = parsed.filter((v) => typeof v === 'string') as string[]
          }
        }

        list = [...list, champ]

        window.localStorage.setItem(KEY, JSON.stringify(list))
        // keep last winner for backwards compatibility
        window.localStorage.setItem('lumera_tournament_winner', champ)
      } catch {
        // ignore storage errors
      }
    }
  }

  const loadPreviousWinners = () => {
    if (typeof window === 'undefined' || !window.localStorage) {
      previousWinners = []
      return
    }

    try {
      const KEY = 'lumera_tournament_winners'
      const raw = window.localStorage.getItem(KEY)
      let names: string[] = []

      if (raw) {
        const parsed = JSON.parse(raw)
        if (Array.isArray(parsed)) {
          names = parsed.filter((v) => typeof v === 'string') as string[]
        }
      } else {
        const single = window.localStorage.getItem('lumera_tournament_winner')
        if (single) {
          names = [single]
        }
      }

      const counts = new Map<string, number>()
      for (const name of names) {
        counts.set(name, (counts.get(name) ?? 0) + 1)
      }

      previousWinners = Array.from(counts.entries())
        .map(([name, wins]) => ({ name, wins }))
        .sort((a, b) => {
          if (b.wins !== a.wins) return b.wins - a.wins
          return a.name.localeCompare(b.name)
        })
    } catch {
      previousWinners = []
    }
  }

  const togglePreviousWinners = () => {
    if (!showPreviousWinners) {
      loadPreviousWinners()
    }
    showPreviousWinners = !showPreviousWinners
  }

  const handleCreateTournamentClick = () => {
    showForm = true
  }

  const addPlayer = () => {
    const name = newPlayerName.trim()
    if (!name) return
    players = [...players, name]
    newPlayerName = ''
    bracket = []
    selectedParticipant = null
    tournamentEnded = false
    winnerName = null
  }

  const applyWinnerToRounds = (
    rounds: Round[],
    roundIndex: number,
    matchIndex: number,
    slot: 'p1' | 'p2'
  ) => {
    const match = rounds[roundIndex]?.[matchIndex]
    if (!match) return

    const winner = slot === 'p1' ? match.p1 : match.p2
    if (!winner) return

    match.winner = winner

    if (roundIndex >= rounds.length - 1) return

    const targetRoundIndex = roundIndex + 1
    const targetMatchIndex = Math.floor(matchIndex / 2)
    const targetSlot: 'p1' | 'p2' = matchIndex % 2 === 0 ? 'p1' : 'p2'

    const nextMatch = rounds[targetRoundIndex]?.[targetMatchIndex]
    if (!nextMatch) return

    nextMatch[targetSlot] = winner
  }

  const createBracket = () => {
    if (players.length < 4) return

    const seeded = [...players]
    let idCounter = 1

    // Determine total slots as next power of two >= number of players
    let slots = 1
    while (slots < seeded.length) {
      slots *= 2
    }

    const matchesCount = slots / 2
    const byes = slots - seeded.length

    const firstRound: Round = []
    let seedIndex = 0

    // Decide which matches should contain a BYE, spreading them across
    // bracket pairs so players with BYEs don't immediately face each other.
    const byeMatchIndexes = new Set<number>()
    let remainingByes = byes

    // First, assign at most one BYE per pair (matches 0–1, 2–3, ...)
    const pairCount = Math.floor(matchesCount / 2)
    for (let pair = 0; pair < pairCount && remainingByes > 0; pair++) {
      const matchIndex = pair * 2
      byeMatchIndexes.add(matchIndex)
      remainingByes--
    }

    // If any BYEs remain, assign them to remaining matches
    for (let i = 0; i < matchesCount && remainingByes > 0; i++) {
      if (!byeMatchIndexes.has(i)) {
        byeMatchIndexes.add(i)
        remainingByes--
      }
    }

    for (let i = 0; i < matchesCount; i += 1) {
      let p1: string | null = null
      let p2: string | null = null

      if (byeMatchIndexes.has(i)) {
        // One player and a BYE in this match
        p1 = seeded[seedIndex++] ?? null
        p2 = null
      } else {
        // Standard match with two players
        p1 = seeded[seedIndex++] ?? null
        p2 = seeded[seedIndex++] ?? null
      }

      firstRound.push({ id: idCounter++, p1, p2, winner: null })
    }

    const rounds: Round[] = [firstRound]
    let prevRound = firstRound

    while (prevRound.length > 1) {
      const nextRound: Round = []

      for (let i = 0; i < prevRound.length; i += 2) {
        nextRound.push({
          id: idCounter++,
          p1: null,
          p2: null,
          winner: null
        })
      }

      rounds.push(nextRound)
      prevRound = nextRound
    }

    // Auto-advance players who have a BYE in the first round
    if (rounds.length > 1) {
      const first = rounds[0]
      first.forEach((match, index) => {
        if (match.p1 && !match.p2) {
          applyWinnerToRounds(rounds, 0, index, 'p1')
        }
      })
    }

    bracket = rounds
    selectedParticipant = null
    tournamentEnded = false
    winnerName = null
  }

  const handleParticipantClick = (
    roundIndex: number,
    matchIndex: number,
    slot: 'p1' | 'p2'
  ) => {
    const match = bracket[roundIndex]?.[matchIndex]
    if (!match) return

    const name = slot === 'p1' ? match.p1 : match.p2
    if (!name) return

    const isSame =
      selectedParticipant &&
      selectedParticipant.roundIndex === roundIndex &&
      selectedParticipant.matchIndex === matchIndex &&
      selectedParticipant.slot === slot

    selectedParticipant = isSame
      ? null
      : {
          roundIndex,
          matchIndex,
          slot,
          name
        }
  }

  const isSelected = (
    roundIndex: number,
    matchIndex: number,
    slot: 'p1' | 'p2'
  ) =>
    !!selectedParticipant &&
    selectedParticipant.roundIndex === roundIndex &&
    selectedParticipant.matchIndex === matchIndex &&
    selectedParticipant.slot === slot

  const confirmWinner = () => {
    if (!selectedParticipant) return

    const { roundIndex, matchIndex, slot } = selectedParticipant
    if (!bracket[roundIndex]?.[matchIndex]) return

    applyWinnerToRounds(bracket, roundIndex, matchIndex, slot)

    // trigger reactivity after nested mutation
    bracket = bracket.map((round) => round.map((match) => ({ ...match })))
    selectedParticipant = null
  }
</script>

<main class="page">
  <header class="header">
    <h1 class="title">Lumera Table Tennis Tournament Organizer</h1>

    <button
      class="ghost-button"
      type="button"
      on:click={togglePreviousWinners}
    >
      {showPreviousWinners ? 'Hide previous winners' : 'Show previous winners'}
    </button>
  </header>

  {#if showPreviousWinners}
    <section class="card winners-card">
      <h2 class="section-title">Previous winners</h2>

      {#if previousWinners.length === 0}
        <p class="no-winners">No previous winners yet.</p>
      {:else}
        <table class="winners-table">
          <thead>
            <tr>
              <th>#</th>
              <th>Player</th>
              <th>Wins</th>
            </tr>
          </thead>
          <tbody>
            {#each previousWinners as entry, index}
              <tr>
                <td>{index + 1}</td>
                <td>{entry.name}</td>
                <td>{entry.wins}</td>
              </tr>
            {/each}
          </tbody>
        </table>
      {/if}
    </section>
  {/if}

  {#if tournamentEnded && winnerName}
    <section class="card winner-page">
      <h2 class="section-title">Tournament Winner</h2>
      <p class="winner-name-display">
        Tournament Winner: <span>{winnerName}</span>
      </p>
    </section>
  {:else}
    {#if !showForm}
      <button class="primary-button" on:click={handleCreateTournamentClick}>
        Create tournament
      </button>
    {:else}
      <section class="card">
        <h2 class="section-title">Add players</h2>

        <form
          class="player-form"
          on:submit|preventDefault={addPlayer}
        >
          <input
            class="input"
            type="text"
            bind:value={newPlayerName}
            placeholder="Player name"
          />
          <button
            class="primary-button"
            type="submit"
          >
            Add player
          </button>
        </form>

        {#if players.length > 0}
          <ul class="player-list">
            {#each players as player, index}
              <li>
                <span class="player-index">{index + 1}.</span>
                <span>{player}</span>
              </li>
            {/each}
          </ul>
        {/if}

        {#if players.length >= 4}
          <button
            class="secondary-button"
            type="button"
            on:click={createBracket}
          >
            Create Bracket
          </button>
        {/if}
      </section>

      {#if bracket.length}
        <section class="card bracket">
          <h2 class="section-title">Bracket</h2>

          <div class="rounds">
            {#each bracket as round, roundIndex}
              <div class="round">
                <h3>{getRoundName(bracket.length, roundIndex)}</h3>
                <ul>
                  {#each round as match, matchIndex}
                    {#if !(roundIndex === 0 && match.p1 && !match.p2)}
                      <li class="match">
                        <span class="match-label">Match {match.id}</span>
                        <span class="match-players">
                          <span
                            class="player-name"
                            class:selected={isSelected(roundIndex, matchIndex, 'p1')}
                            on:click={() =>
                              handleParticipantClick(roundIndex, matchIndex, 'p1')}
                          >
                            {match.p1 ?? 'TBD'}
                          </span>
                          <span class="vs">vs</span>
                          <span
                            class="player-name"
                            class:selected={isSelected(roundIndex, matchIndex, 'p2')}
                            on:click={() =>
                              handleParticipantClick(roundIndex, matchIndex, 'p2')}
                          >
                            {match.p2 ?? (roundIndex === 0 ? 'BYE' : 'TBD')}
                          </span>
                        </span>
                        {#if match.winner}
                          <span class="winner-label">Winner: {match.winner}</span>
                        {/if}
                        {#if isSelected(roundIndex, matchIndex, 'p1') || isSelected(roundIndex, matchIndex, 'p2')}
                          <button
                            class="primary-button select-winner-button"
                            type="button"
                            on:click={confirmWinner}
                          >
                            Select winner ({selectedParticipant?.name})
                          </button>
                        {/if}
                      </li>
                    {/if}
                  {/each}
                </ul>
              </div>
            {/each}
          </div>

          {#if getChampion()}
            <button
              class="secondary-button end-tournament-button"
              type="button"
              on:click={endTournament}
            >
              End the tournament
            </button>
          {/if}
        </section>
      {/if}
    {/if}
  {/if}
</main>

<style>
  .page {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1.5rem;
    padding: 2rem;
    text-align: center;
  }

  .title {
    font-size: 2rem;
  }

  .header {
    width: 100%;
    max-width: 640px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .card {
    width: 100%;
    max-width: 640px;
    background: rgba(15, 23, 42, 0.7);
    border-radius: 1.25rem;
    padding: 1.75rem 1.5rem;
    box-shadow: 0 24px 60px rgba(15, 23, 42, 0.6);
    border: 1px solid rgba(148, 163, 184, 0.25);
    backdrop-filter: blur(16px);
  }

  .section-title {
    font-size: 1.25rem;
    margin-bottom: 1rem;
  }

  .player-form {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  @media (min-width: 640px) {
    .player-form {
      flex-direction: row;
      align-items: center;
    }
  }

  .input {
    flex: 1;
    padding: 0.65rem 0.9rem;
    border-radius: 999px;
    border: 1px solid rgba(148, 163, 184, 0.7);
    background: rgba(15, 23, 42, 0.7);
    color: #e5e7eb;
    font-size: 0.95rem;
    outline: none;
  }

  .input:focus {
    border-color: #2563eb;
    box-shadow: 0 0 0 1px rgba(37, 99, 235, 0.5);
  }

  .primary-button {
    padding: 0.75rem 1.5rem;
    border-radius: 999px;
    border: none;
    background: #2563eb;
    color: white;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 10px 25px rgba(37, 99, 235, 0.35);
    transition: transform 120ms ease, box-shadow 120ms ease, background 120ms ease;
  }

  .primary-button:hover {
    background: #1d4ed8;
    transform: translateY(-1px);
    box-shadow: 0 14px 30px rgba(37, 99, 235, 0.45);
  }

  .primary-button:active {
    transform: translateY(0);
    box-shadow: 0 6px 16px rgba(37, 99, 235, 0.35);
  }

  .secondary-button {
    margin-top: 1rem;
    padding: 0.65rem 1.4rem;
    border-radius: 999px;
    border: 1px solid #22c55e;
    background: transparent;
    color: #bbf7d0;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 120ms ease, color 120ms ease, transform 120ms ease,
      box-shadow 120ms ease;
    box-shadow: 0 12px 30px rgba(34, 197, 94, 0.25);
  }

  .secondary-button:hover {
    background: #22c55e;
    color: #022c22;
    transform: translateY(-1px);
    box-shadow: 0 16px 40px rgba(34, 197, 94, 0.4);
  }

  .secondary-button:active {
    transform: translateY(0);
    box-shadow: 0 8px 20px rgba(34, 197, 94, 0.3);
  }

  .player-list {
    list-style: none;
    padding: 0;
    margin: 1rem 0 0;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    font-size: 0.95rem;
  }

  .player-list li {
    display: flex;
    gap: 0.5rem;
    align-items: center;
  }

  .player-index {
    color: #9ca3af;
    width: 1.5rem;
    text-align: right;
  }

  .bracket {
    margin-top: 1.25rem;
  }

  .rounds {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  @media (min-width: 768px) {
    .rounds {
      flex-direction: row;
      align-items: flex-start;
      justify-content: center;
    }
  }

  .round h3 {
    font-size: 0.95rem;
    margin-bottom: 0.5rem;
    color: #9ca3af;
  }

  .round ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }

  .match {
    padding: 0.5rem 0.6rem;
    border-radius: 0.75rem;
    border: 1px solid rgba(148, 163, 184, 0.35);
    background: rgba(15, 23, 42, 0.8);
    font-size: 0.85rem;
  }

  .match-label {
    display: block;
    margin-bottom: 0.15rem;
    color: #9ca3af;
  }

  .match-players {
    display: flex;
    align-items: center;
    gap: 0.25rem;
  }

  .vs {
    color: #6b7280;
  }

  .player-name {
    cursor: pointer;
    padding: 0.05rem 0.35rem;
    border-radius: 999px;
    transition: background 120ms ease, color 120ms ease, box-shadow 120ms ease;
  }

  .player-name:hover {
    background: rgba(55, 65, 81, 0.9);
    box-shadow: 0 0 0 1px rgba(148, 163, 184, 0.6);
  }

  .player-name.selected {
    background: #22c55e;
    color: #022c22;
    box-shadow: 0 0 0 1px rgba(22, 163, 74, 0.9);
  }

  .winner-label {
    display: block;
    margin-top: 0.25rem;
    font-size: 0.8rem;
    color: #a3e635;
  }

  .select-winner-button {
    margin-top: 1.25rem;
  }

  .winner-page {
    text-align: center;
  }

  .winner-name-display {
    margin-top: 0.75rem;
    font-size: 1.05rem;
  }

  .winner-name-display span {
    font-weight: 700;
  }

  .end-tournament-button {
    margin-top: 1.5rem;
  }

  .ghost-button {
    border-radius: 999px;
    border: 1px solid rgba(148, 163, 184, 0.7);
    background: transparent;
    color: #e5e7eb;
    font-size: 0.8rem;
    padding: 0.35rem 0.75rem;
    cursor: pointer;
    white-space: nowrap;
    transition: background 120ms ease, color 120ms ease, border-color 120ms ease;
  }

  .ghost-button:hover {
    background: rgba(30, 64, 175, 0.5);
    border-color: #60a5fa;
  }

  .winners-card {
    margin-top: 1rem;
  }

  .winners-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 0.75rem;
    font-size: 0.9rem;
  }

  .winners-table th,
  .winners-table td {
    padding: 0.4rem 0.5rem;
    text-align: left;
  }

  .winners-table th {
    font-weight: 600;
    color: #9ca3af;
    border-bottom: 1px solid rgba(148, 163, 184, 0.5);
  }

  .winners-table tbody tr:nth-child(even) {
    background: rgba(15, 23, 42, 0.7);
  }

  .winners-table td:first-child {
    width: 2rem;
  }

  .no-winners {
    margin-top: 0.5rem;
    font-size: 0.9rem;
    color: #9ca3af;
  }
</style>
