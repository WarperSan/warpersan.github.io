<script>
    import { asset } from "$app/paths";
</script>

<svelte:head>
    <title>Boulder Dash</title>
    <link rel="icon" href="" type="image/x-icon" />
    <meta name="title" content="Boulder Dash" />
    <meta
        name="description"
        content="A C# remake of Boulder Dash developed as a final school project. Includes a custom level editor and fully translated interface."
    />
    <meta name="author" content="WarperSan" />
    <meta
        name="keywords"
        content="Boulder Dash, C# Game, School Project, Game Development, Level Editor, GitHub Game, Retro Game Remake, WarperSan"
    />
</svelte:head>

<article>
    <section>
        <h3>Story</h3>
        <p>
            This isn't a personal project. As a final project for school, we had
            to make the game <strong>Boulder Dash</strong> in C#. We had (<i>
                probably
            </i>) around 3-4 weeks to do it. If you want to look at the code
            or/and try the game, you can find the source code
            <a
                href="https://github.com/WarperSan/Boulder-Dash"
                target="_blank"
            >
                here
            </a>. Note that the comments are written in French
            <i>my native language</i>. Before posting the code on GitHub, I
            translated the few menus in order to allow anyone to try it.
        </p>

        <p>
            I overkilled the project and made a lot more than requested. For
            example, I made an entire level editor. For context, people in the
            class just learned to code and I had a few years of experience
            beforehand.
        </p>

        <p>
            Sadly, I don't have many pictures of the project. In fact, the
            previous images were taken for this. This is still a piece of my
            learning of C# and coding in general.
        </p>
    </section>
    <section>
        <h3>Gallery</h3>
        <img
            src={asset("/assets/images/pages/boulder-dash/main-menu.png")}
            title="Image of the main menu"
            style="width: 100%;"
            alt="Main menu"
        />
        <img
            src={asset("/assets/images/pages/boulder-dash/level-editor.png")}
            title="Image of the level editor"
            style="width: 100%;"
            alt="Level editor"
        />
    </section>
</article>
