# Бабочка (Butterfly)

Track 3 of 7 on «Ностальгия» (_Nostalgiya_, “Nostalgia”), the album by Полуживые (_Poluzhivye_), on poems by Arseny Tarkovsky.

On the site: https://vovazakharov.com/music/butterfly-rock

## Files

- `butterfly-rock_mix.mp3` — the mix, unmastered: what the master was made from.
- `Полуживые - Бабочка.mp3` — the master. The mix survives only as an mp3, so the master is one too.
- `mastering/` — the script that made the master: `master.py`, the `spectrum.py` it imports, and their `requirements.txt`.

## How it was mastered

```sh
pip install -r mastering/requirements.txt
python mastering/master.py butterfly-rock_mix.mp3 ref.flac butterfly-rock.mp3
```

with `ffmpeg` on `PATH` and the reference below saved as `ref.flac`. Half
strength (`master.py`'s default): Matchering matches the mix to the reference,
half of the EQ difference goes onto the mix, and a limiter keeps the decoded
file under -1 dBTP. `master.py`'s docstring has the whole chain.

## The reference

«Прощание» (_Proshchaniye_, “Farewell”), Полуживые, from «Папа-море», at [vovas-music/wangwei@503bb3d](https://github.com/vovas-music/wangwei/blob/503bb3d6141440a3afeb5d07a073a279942383c1/Poluzhivye%20-%20Proshchaniye.flac) — raw download:
https://raw.githubusercontent.com/vovas-music/wangwei/503bb3d6141440a3afeb5d07a073a279942383c1/Poluzhivye%20-%20Proshchaniye.flac

It was picked blind: three catalogue masters each mastered the mix, and the
operator ranked them unlabelled, loudness-matched, before learning which was
which. It is linked rather than copied here, since it already lives in this
organization.
