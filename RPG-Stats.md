```python
def nxp(lv):
    if lv < 15:
        return int(((lv ** 3) * (((lv + 1) / 3.0) + 24)) / 50.0)
    elif lv < 36:
        return int(((lv ** 3) * (lv + 14)) / 50.0)
    return int(((lv ** 3) * ((lv / 2.0) + 32)) / 50.0)


def hpg(lv):
    if lv < 15:
        return 23
    elif lv < 36:
        return 192
    return 347

def mpg(lv):
    if lv < 15:
        return 3
    elif lv < 36:
        return 17
    return 37

def patkg(lv):
    if lv < 15:
        return 1
    elif lv < 37:
        return 3
    return 4

def pdefg(lv):
    if lv < 29:
        return 1
    elif lv < 45:
        return 4
    return 7

chp = 16
cmp = 12
patk = 3
pdef = 3
xp = 0
txp = 0

hps = []
mps = []
patks = []
pdefs = []
txps = []

out = []
for level in range(1, 51):
    if level > 1:
        k = nxp(level + 3) - nxp(level - 1)
        xp += k
        txp += xp
    if level == 50:
        xp = 0
    out.append(f"XP: {txp:10}    NEXT XP: {xp:10}    Lv {level:2}    HP: {chp:4}    MP: {cmp:3}    P ATK: {patk:3}    P DEF: {pdef:3}")
    if level == 1:
        out.append("-" * 105)

    txps.append(txp)
    hps.append(chp)
    mps.append(cmp)
    patks.append(patk)
    pdefs.append(pdef)

    chp += hpg(level)
    cmp += mpg(level)
    patk += patkg(level)
    pdef += pdefg(level)

print('\n'.join(out))

print({ 'xp' : txps, 'hp' : hps, 'mp' : mps, 'atk' : patks, 'def' : pdefs })


```