<script>
    import { asset } from "$app/paths";
</script>

<svelte:head>
    <title>BTD6 Boss Mods</title>
    <link
        rel="icon"
        href="https://play-lh.googleusercontent.com/4te8y2It_nyY4yX5jcSEFaTDro98302l9EnSbkJyCobGUo8GWxteV_8kJ8nlXyStxw"
        type="image/x-icon"
    />
    <meta name="title" content="BTD6 Boss Mods" />
    <meta
        name="description"
        content="A custom Bloons TD 6 modding project introducing unique bosses to the game. Includes Boss Pack, Boss Integration API, and Boss Pack Reborn."
    />
    <meta name="author" content="WarperSan" />
    <meta
        name="keywords"
        content="BTD6 Boss Mods, Bloons TD 6 Modding, Boss Pack, Boss Integration, BTD6 API, WarperSan Mods, BTD6 Custom Bosses, Unity Mods, Game Modding"
    />
</svelte:head>

<article>
    <section>
        <h1>BTD6 Boss Mods</h1>
        <p>
            I became a BTD6 modder on August 7th 2022. After releasing my first
            mod, I was brewing new mod ideas. In this community, you have 3
            types of mods:
        </p>

        <ul>
            <li>Tower mods (custom towers)</li>
            <li>Map mods (custom maps)</li>
            <li>Others (miscellaneous stuff)</li>
        </ul>

        <p>
            But there were no mod for modded bosses (<i>
                except from DatJaneDoe, but they were mostly private
            </i>).
        </p>
    </section>
    <section>
        <h2 id="boss-pack">Boss Pack</h2>
        <p>
            On January 10, 2023, I released the "first" boss mod:
            <a href="https://github.com/WarperSan/BossPack">
                <strong>Boss Pack</strong>
            </a>. And it went as bad as expected. The first Youtuber who played
            it directly found several glitches. A sad moment, to be totally
            honest. Sadly, I have no picture for this era. The only things I
            could find are videos from Youtubers who played the mod. In this
            version, the user could only pick one boss per round.
        </p>

        <iframe src="https://www.youtube.com/embed/AAkfuAW8JXw"></iframe>

        <p>Other videos made on this version:</p>

        <div style="display: flex">
            <iframe src="https://www.youtube.com/embed/24H-8Dz9H6Y" scale="0.5"
            ></iframe>
            <iframe src="https://www.youtube.com/embed/73Cjfxvzlu8" scale="0.5"
            ></iframe>
            <iframe src="https://www.youtube.com/embed/EAU9h1Zdvd4" scale="0.5"
            ></iframe>
        </div>

        <p>
            Like I said, no one really did boss so there were no API for it.
            This version was buggy and hard to use. Here is a template of a boss
            with this API:
        </p>

        <script
            src="https://gist.github.com/WarperSan/8bef7ee742133d293e862eaad83d407a.js"
        ></script>

        <p>
            As you can see, not easy to use. Therefore, I worked with someone in
            the making of the new API.
        </p>
    </section>
    <section>
        <h2 id="boss-intergration">Boss Integration</h2>
        <p>
            On June 26, 2023, the new API was
            <a href="https://github.com/WarperSan/BossIntegration">
                released
            </a>! This version of the API is way better than the previous one.
            Here is the same code, but from the new API:
        </p>

        <script
            src="https://gist.github.com/WarperSan/5fd45d04c8e256817f802c5279ea42ff.js"
        ></script>

        <p>
            It is WAY better, no doubt. Previously, the mod required a restart
            of the game if the player changes the selected bosses. Now, the
            player can change bosses without leaving the game. A side effect of
            this made it possible to have multiple bosses at once. Along with
            this, the mod gave an in-game interface that allowed the player to
            look at the stats of the bosses. Before, the player had to look on
            the README of the mod to find the details.
        </p>
    </section>
    <section>
        <h2 id="boss-pack-reborn">Boss Pack Reborn</h2>
        <p>
            This was my last cry to get modders into custom bosses. Sadly, it
            didn't work
            <i>except for DatJanDoe</i>. Apparently, I have no screenshot of the
            bosses after the release. To be honest, I might have been tired of
            seeing bosses. Nevertheless, I still found a iframe showcasing this
            version of the mod:
        </p>

        <iframe src="https://www.youtube.com/embed/vqrwoE0k8cQ"></iframe>

        <p>
            I loved making this mod and I thank everyone who helped me to make
            it! Although this is not my last mod, I will always be known as "The
            Boss Guy" <i>or, at least, the second one</i>.
        </p>
    </section>
    <section>
        <h3 id="gallery">Gallery</h3>
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/v0.1-boss-menu.png",
            )}
            title="First ever version of the boss menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/v0.2-boss-menu.png",
            )}
            title="Version darker and with a description"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-special-effect-border-with.png",
            )}
            title="Small box showing the special effects of the boss (Effects)"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-special-effects-border-without.png",
            )}
            title="Small box showing the special effects of the boss (No Effects)"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-special-effects-with.png",
            )}
            title="Special effects of the boss (no box)"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-button-test-0.png",
            )}
            title="First position of the boss button"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/in-game-boss-bars.png",
            )}
            title="The mod shows the bosses HP with their own health bar"
        />
        <img
            src={asset("/assets/images/pages/btd6-boss-mods/v1-boss-menu.png")}
            title="Final look of the boss menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-menu-icon-test-0.png",
            )}
            title="First option tried while making the boss icon in the select menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-menu-icon-test-1.png",
            )}
            title="Second option tried while making the boss icon in the select menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/boss-menu-icon-test-2.png",
            )}
            title="Third option tried while making the boss icon in the select menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/v0-boss-toggle-menu.png",
            )}
            title="First version of the boss toggle menu"
        />
        <img
            src={asset(
                "/assets/images/pages/btd6-boss-mods/v1-boss-toggle-menu.png",
            )}
            title="Second version of the boss toggle menu"
        />
    </section>
</article>
