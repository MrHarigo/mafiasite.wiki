-- ### Sql script for PgAdmin4 (v3.0) Postgresql

        CREATE DATABASE mafiasite;
        CREATE TABLE users(
        nickname character varying(36) NOT NULL,
        password character varying(32),
        photo character varying(120),
        experience integer,
        is_admin boolean,
        games_played integer,
        games_won integer,
        games_lost integer,
        games_won_as_red integer,
        games_lost_as_red integer,
        games_won_as_black integer,
        games_lost_as_black integer,
        games_won_as_don integer,
        games_lost_as_don integer,
        games_won_as_sheriff integer,
        games_lost_as_sheriff integer,
        games_won_as_civilian integer,
        games_lost_as_civilian integer,
        games_won_as_mafia integer,
        games_lost_as_mafia integer,
        is_at_evening boolean,
        CONSTRAINT users_pkey PRIMARY KEY (nickname)
        );
        CREATE TABLE topics(
        id integer NOT NULL DEFAULT nextval('topics_id_seq'::regclass),
        text character varying(2540) ,
        header character varying ,
        CONSTRAINT topics_pkey PRIMARY KEY (id)
        );
        CREATE TABLE feeds(
        id integer NOT NULL DEFAULT nextval('feeds_id_seq'::regclass),
        text character varying(2540),
        header character varying,
        CONSTRAINT feeds_pkey PRIMARY KEY (id)
        );
        CREATE TABLE games(
        id integer NOT NULL DEFAULT nextval('games_id_seq'::regclass),
        player_civilian_1 character varying(36) ,
        player_civilian_2 character varying(36) ,
        player_civilian_3 character varying(36) ,
        player_civilian_4 character varying(36) ,
        player_civilian_5 character varying(36) ,
        player_civilian_6 character varying(36) ,
        player_mafia_1 character varying(36) ,
        player_mafia_2 character varying(36),
        player_don character varying(36) ,
        player_sheriff character varying(36) ,
        date date,
        winner_team character varying,
        CONSTRAINT games_pkey PRIMARY KEY (id),
        CONSTRAINT games_player_civilian_1_fkey FOREIGN KEY (player_civilian_1)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_civilian_2_fkey FOREIGN KEY (player_civilian_2)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_civilian_3_fkey FOREIGN KEY (player_civilian_3)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_civilian_4_fkey FOREIGN KEY (player_civilian_4)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_civilian_5_fkey FOREIGN KEY (player_civilian_5)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_civilian_6_fkey FOREIGN KEY (player_civilian_6)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_don_fkey FOREIGN KEY (player_don)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_mafia_1_fkey FOREIGN KEY (player_mafia_1)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_mafia_2_fkey FOREIGN KEY (player_mafia_2)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT games_player_sheriff_fkey FOREIGN KEY (player_sheriff)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        );

        CREATE TABLE cookies(
        id character varying(36) ,
        token character varying(32) ,
        CONSTRAINT cookies_id_fkey FOREIGN KEY (id)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        );

        CREATE TABLE mafia_evenings(
        id integer NOT NULL DEFAULT nextval('mafia_evenings_id_seq'::regclass),
        player_1 character varying(36) ,
        player_2 character varying(36) ,
        player_3 character varying(36) ,
        player_4 character varying(36) ,
        player_5 character varying(36) ,
        player_6 character varying(36) ,
        player_7 character varying(36) ,
        player_8 character varying(36) ,
        player_9 character varying(36) ,
        player_10 character varying(36) ,
        CONSTRAINT mafia_evenings_pkey PRIMARY KEY (id),
        CONSTRAINT mafia_evenings_player_10_fkey FOREIGN KEY (player_10)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_1_fkey FOREIGN KEY (player_1)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_2_fkey FOREIGN KEY (player_2)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_3_fkey FOREIGN KEY (player_3)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_4_fkey FOREIGN KEY (player_4)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_5_fkey FOREIGN KEY (player_5)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_6_fkey FOREIGN KEY (player_6)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_7_fkey FOREIGN KEY (player_7)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_8_fkey FOREIGN KEY (player_8)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT mafia_evenings_player_9_fkey FOREIGN KEY (player_9)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        );

        CREATE TABLE posts(
        id integer NOT NULL DEFAULT nextval('posts_id_seq'::regclass),
        author character varying(36) ,
        topic integer,
        text character varying(1280) ,
        CONSTRAINT posts_pkey PRIMARY KEY (id),
        CONSTRAINT posts_author_fkey FOREIGN KEY (author)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT posts_topic_fkey FOREIGN KEY (topic)
        REFERENCES public.topics (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        );

        CREATE TABLE comments(
        id integer NOT NULL DEFAULT nextval('comments_id_seq'::regclass),
        author character varying(36) ,
        feed integer,
        text character varying(1280),
        topic integer,
        game integer,
        CONSTRAINT comments_pkey PRIMARY KEY (id),
        CONSTRAINT comments_author_fkey FOREIGN KEY (author)
        REFERENCES public.users (nickname) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
        CONSTRAINT comments_feed_fkey FOREIGN KEY (feed)
        REFERENCES public.feeds (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        )
