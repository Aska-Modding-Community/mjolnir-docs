---
title: Анимации
---

# Анимации

`CharacterAnimator` проигрывает анимации на персонаже — игрока или жителя одинаково: собственные клипы игры и клипы
мода, поверх собственной анимации персонажа. Он в главной библиотеке, `Mjolnir.SDK`. Модуль `Mjolnir.SDK.Animation`
связывает его с игрой и добавляет собственные анимации, маски и [скины](#skins) мода: для них подключите `Mjolnir.SDK.Animation.dll` и
добавьте `using Mjolnir.SDK.Animation;`.

```csharp
CharacterAnimator player = LocalPlayer.Animator;        // Mjolnir.SDK.Player
CharacterAnimator villager = Residents.All[0].Animator;  // Mjolnir.SDK.AI
```

Аниматор принадлежит одному персонажу: после загрузки возьмите его заново. Без персонажа он пуст и ничего не играет.

## Воспроизведение {/* #playing */}

```csharp
AnimationInfo? wave = Animations.Find("aska_wave");
if (wave != null)
    LocalPlayer.Animator.Play(wave, new AnimationOptions { Mask = AnimationMask.UpperBody });   // ноги продолжают идти
```

`Animations.All` перечисляет все клипы: игры — по имени ассета (`aska_wave`, `peasant_male_walk`, `aska_dodge_front`…),
модов — по полному имени `<mod id>.<name>`. `Animations.Find` принимает любое из них. Консольная команда `anims <words>`
перечисляет их. Клипы игры известны, когда игра их загрузила, — при её запуске: в `OnLoad` их ещё нет, поэтому ищите
их в момент воспроизведения.

Одновременно играет одна анимация. Новая перехватывает управление, предыдущая угасает; собственная анимация игры
продолжается под ней и возвращается, когда она кончается.

| `AnimationOptions` | По умолчанию | Что |
|---|---|---|
| `Loop` | `false` | Играет снова и снова до `Duration` или `Stop` |
| `Speed` | `1` | Скорость воспроизведения, больше 0 |
| `FadeIn`, `FadeOut` | 0,2 с | Плавный вход поверх анимации игры и выход обратно |
| `Duration` | длина клипа | Сколько играет, включая выход; с `Loop` — до остановки |
| `Mask` | всё тело | Кости, которые она двигает, например `AnimationMask.UpperBody` |
| `RootMotion` | `false` | Клип двигает персонажа через движение самой игры, которое держит его на земле и останавливает у стен |
| `MoveSpeed` | 0 для всего тела, 1 с маской | Какая часть собственной ходьбы персонажа проходит, от 0 до 1: игрока или жителя, идущего по своим делам |

`AnimationMask.UpperBody` — позвоночник, шея, голова и руки; таз и ноги остаются за анимацией игры.

## Воспроизведение как объект {/* #the-playback */}

`Play` возвращает `AnimationPlayback`:

```csharp
AnimationInfo wave = Animations.Find("aska_wave")!;
AnimationPlayback playback = LocalPlayer.Animator.Play(wave, new AnimationOptions { Mask = AnimationMask.UpperBody })
                                         .At(System.TimeSpan.FromSeconds(0.5), () => Notify.Message("Hello"));
playback.Ended += (_, e) => Log.Info(e.WasStopped ? "Interrupted" : "Done");
```

| Свойство или метод | Что |
|---|---|
| `At(time, action)` | Выполняет действие, когда клип доходит до этого времени при скорости 1. Зацикленный клип выполняет его на каждом круге |
| `Ended` | Срабатывает один раз, когда анимация доиграла или её остановили (`WasStopped`): мод, другая анимация, уход персонажа |
| `IsPlaying`, `Time` | Играет ли ещё (угасание считается) и сколько клипа проиграно |
| `Speed` | Читается и меняется во время игры |
| `Stop()`, `Dispose()` | Плавно возвращают персонажа анимации игры |

`CharacterAnimator.Current` — текущее воспроизведение, `Stop()` останавливает его. Вызванный не из главного потока,
`Play` начинает на следующем кадре; события и действия `At` выполняются в главном потоке.

## Эмоции и кости {/* #emotes-and-bones */}

- `PlayEmote(Emote.Sit | Wave | Cheer | Skal)` проигрывает одну из эмоций игры, как колесо эмоций. Игра показывает её
  остальным игрокам. `false` без персонажа.
- `Bone(name)` даёт кость собственного скелета персонажа, например `Bip001 R Hand`, `Bip001 Head` или
  `Bone hand_weapon`, чтобы закрепить на ней эффект мода. `null` без персонажа или такой кости.
- `Rig` называет скелет так же, как [mod kit](mod-kit.md#the-games-skeletons): `ragnar` или `aska` (два персонажа
  игрока), `peasant_male`, `peasant_female` (жители). Имена костей у всех четырёх одинаковые, так что клип одного играет
  на остальных; пропорции у них разные, поэтому клип, сделанный для игрока, на жителе может выглядеть чуть иначе.

## Жители {/* #villagers */}

Анимация всего тела удерживает персонажа на месте — игрока и жителя одинаково; анимация через маску даёт ему идти.
Собственный разум жителя тем временем продолжает работу: удержанный в пути, он стоит, а потом идёт дальше; на работе он
продолжает работать под анимацией. Поэтому:

- чтобы забрать его от текущего занятия на сколько нужно (поклониться, станцевать, сотворить заклинание на месте), дайте
  ему работу с шагом `Play`. Работа забирает его по приоритету и после возвращает;
- для короткой остановки в пути, например поклона встречному, проигрывайте анимацию всего тела напрямую: он
  останавливается, играет и идёт дальше;
- для жеста без остановки, например взмаха рукой на ходу, проигрывайте через `AnimationMask.UpperBody`.

```csharp
Residents.AddJob("wave_back", priority: _ => 12f)
         .Play("aska_wave", duration: System.TimeSpan.FromSeconds(3));
```

`ResidentJob.Play(animation, options, duration)` принимает `AnimationInfo` или имя, которое ищется при старте шага, —
работы создаются в `OnLoad`. Шаг закончен, когда анимация кончилась или вышло `duration` (зацикленная анимация играет до
этого момента). Другой квест, забравший жителя, останавливает её. См. [Жители и работы](residents.md).

## Собственные анимации мода {/* #a-mods-own-animations */}

Клипы делаются на скелетах игры в [mod kit](mod-kit.md#making-animations) — в Unity, Blender или из Mixamo — и
поставляются в AssetBundle. Собственные клипы игры проигрываются по имени и никогда не поставляются.

```csharp title="BowMod.cs"
using Mjolnir.SDK;
using Mjolnir.SDK.Animation;
using Mjolnir.SDK.Player;
using Mjolnir.SDK.UI;

namespace BowMod;

[ModManifest("author.bow", "Bow", "1.0.0")]
public sealed class BowMod : Mod
{
    public override void OnLoad()
    {
        ModAnimation bow = Animations.Add("bow", "bundles/anims", "Bow");
        AnimationMask arms = AnimationMask.Add("arms", "bundles/anims", "Arms");

        HotKeys.Add(KeyGesture.Parse("F9"), () => LocalPlayer.Animator.Play(bow));
        HotKeys.Add(KeyGesture.Parse("F10"), () => LocalPlayer.Animator.Play(bow, new AnimationOptions { Mask = arms }));
    }
}
```

- `Animations.Add(name, bundle, asset)` добавляет клип `asset` из файла бандла относительно папки мода. Имя — буквы,
  цифры и подчёркивания; полное имя — `<mod id>.<name>`. Клип загружается при первом воспроизведении.
- `AnimationMask.Add(name, bundle, asset)` добавляет маску аватара, пути в которой идут от корня скелета игры
  (`master/Bip001/…`); их делает набор.
- Добавляйте и то и другое в `OnLoad`. Повторное добавление того же имени возвращает уже добавленное.

Пример мода `Mjolnir.AnimationsExample` играет только собственные клипы игры: F9 поднимает тост (`aska_idle_skal`), и
жители в пределах 12 м отвечают тостом через работу, F10 делает уклонение вперёд с root motion (`aska_dodge_front`), F11
машет рукой на ходу через маску верхней части тела (`aska_wave`).

## Скины {/* #skins */}

Скин — собственный меш мода, сделанный на скелете игры: броня, одежда, упряжь. Персонаж его надевает, и скин
сгибается вместе с собственными костями персонажа. Моделируйте его в Blender на скелете, который экспортирует mod kit, а
mod kit соберёт его в бандл мода, по ассету на меш, с именем объекта меша (см.
[Броня и одежда](mod-kit.md#armour-and-clothes)). Скинам нужен Mjolnir 0.4.10 или новее.

```csharp title="DogArmourMod.cs"
using System.Collections.Generic;
using Mjolnir.SDK;
using Mjolnir.SDK.Animation;
using Mjolnir.SDK.UI;
using UnityEngine;

namespace DogArmourMod;

[ModManifest("author.dogarmour", "Dog Armour", "1.0.0")]
public sealed class DogArmourMod : Mod
{
    private ModSkin _chest = null!;
    private readonly List<WornSkin> _worn = new();

    public override void OnLoad()
    {
        _chest = Skins.Add("chest", "bundles/chest", "SM_Dog_Chest");
        HotKeys.Add(KeyGesture.Parse("F9"), Toggle);
    }

    // F9 надевает броню на всех собак вокруг и снимает её снова.
    private void Toggle()
    {
        if (_worn.Count > 0)
        {
            foreach (WornSkin worn in _worn) worn.Dispose();
            _worn.Clear();
            return;
        }
        foreach (Animator animator in Object.FindObjectsByType<Animator>(FindObjectsInactive.Exclude, FindObjectsSortMode.None))
            if (animator.avatar != null && animator.avatar.name == "dogAvatar" && _chest.Wear(animator.transform) is { } worn)
                _worn.Add(worn);
    }
}
```

- `Skins.Add(name, bundle, asset)` добавляет скин `asset` из файла бандла, путь от папки мода. Имя — буквы, цифры и
  подчёркивания; полное имя — `<mod id>.<name>`, его принимает `Skins.Find`. Добавляйте скины в `OnLoad`; повторное
  добавление того же имени возвращает уже добавленный. Бандл загружается, когда его скин надевают впервые.
- `ModSkin.Wear(character)` надевает скин и возвращает `WornSkin`. `character` — объект персонажа или любой объект над
  его скелетом. Кости скина находятся под ним по путям от корневой кости скелета (`RigRoot/…` у собак и оленей,
  `master/…` у людей и большинства зверей). Скин висит под персонажем, поэтому ходит вместе с ним.
- `Wear` возвращает `null` и пишет в лог причину, когда скин надеть нельзя: не из главного потока, нет бандла или
  ассета, или у персонажа нет одной из его костей (скин сделан для другого скелета).

| `WornSkin` | Что |
|---|---|
| `Skin` | Надетый скин |
| `IsWorn` | Надет ли ещё: не снят, и его персонаж ещё в мире |
| `IsVisible` | Показывает или прячет его; спрятанный скин остаётся надетым |
| `Dispose()` | Снимает его |

Скин рисуется на слое собственных мешей персонажа. Материалы у него собственные, мода, из бандла.

**Ещё не сделано:** надетый скин виден только на той машине, которая его надела (см. ниже), и ничто не связывает скин с
предметом, который персонаж экипирует: мод сам решает, когда его надеть и снять.

## Мультиплеер {/* #multiplayer */}

Анимация, проигранная через `CharacterAnimator`, показывается на машинах других игроков, у которых стоит тот же мод.
Там место персонажа приходит по сети, поэтому ни root motion, ни удержание ходьбы не действуют. Эмоции идут через механику самой
игры: их проигрывает владелец персонажа, а игра показывает их всем.

Надетый скин по сети не передаётся: каждая машина показывает то, что надели её собственные моды. Мод, который одевает
персонажа, делает это на каждой машине, где он запущен, так, как решает там.

## Консоль {/* #console */}

| Команда | Что |
|---|---|
| `anims [words]` | Перечисляет анимации, в именах которых есть эти слова |
| `anim <animation> [loop] [upper] [move] [villager]` | Проигрывает анимацию на игроке или на ближайшем жителе |
| `animstop [villager]` | Останавливает её |
| `emote <sit\|wave\|cheer\|skal> [villager]` | Проигрывает одну из эмоций игры |
