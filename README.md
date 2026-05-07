#include <SDL2/SDL.h>
#include <SDL2/SDL_ttf.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <math.h>
#define TCACHE_SIZE 256

typedef struct {
    char       key[128];   /* fonte_ptr|text|r|g|b */
    SDL_Texture *tex;
    int        w, h;
    Uint32     last_used;
} TCacheEntry;

static TCacheEntry tcache[TCACHE_SIZE];
static int         tcache_n = 0;
static Uint32      tcache_frame = 0;

static SDL_Texture* tcache_get(SDL_Renderer *r, TTF_Font *font,
                                const char *text, SDL_Color col,
                                int *out_w, int *out_h) {
    char key[128];
    snprintf(key, sizeof(key), "%p|%s|%u%u%u", (void*)font, text,
             col.r, col.g, col.b);

    /* Chercher en cache */
    for (int i = 0; i < tcache_n; i++) {
        if (strcmp(tcache[i].key, key) == 0) {
            tcache[i].last_used = tcache_frame;
            *out_w = tcache[i].w;
            *out_h = tcache[i].h;
            return tcache[i].tex;
        }
    }

    /* Eviction LRU si plein */
    int slot = tcache_n < TCACHE_SIZE ? tcache_n++ : 0;
    if (tcache_n == TCACHE_SIZE) {
        Uint32 oldest = tcache[0].last_used;
        for (int i = 1; i < TCACHE_SIZE; i++) {
            if (tcache[i].last_used < oldest) { oldest = tcache[i].last_used; slot = i; }
        }
        if (tcache[slot].tex) SDL_DestroyTexture(tcache[slot].tex);
    }

    SDL_Surface *s = TTF_RenderUTF8_Blended(font, text, col);
    if (!s) { *out_w = 0; *out_h = 0; return NULL; }
    SDL_Texture *t = SDL_CreateTextureFromSurface(r, s);
    strncpy(tcache[slot].key, key, 127);
    tcache[slot].tex       = t;
    tcache[slot].w         = s->w;
    tcache[slot].h         = s->h;
    tcache[slot].last_used = tcache_frame;
    SDL_FreeSurface(s);
    *out_w = tcache[slot].w;
    *out_h = tcache[slot].h;
    return t;
}

static void tcache_flush(void) {
    for (int i = 0; i < tcache_n; i++)
        if (tcache[i].tex) { SDL_DestroyTexture(tcache[i].tex); tcache[i].tex = NULL; }
    tcache_n = 0;
}

#define W   1100
#define H   740
#define NAV_H  130   /* hauteur totale header+nav */

#define MAX_COMPTES   100
#define MAX_HISTORY   20  
#define CSV_FILE      "Data.csv"

#define ECRAN_ACCUEIL   0
#define ECRAN_LISTE     1
#define ECRAN_CREER     2
#define ECRAN_LOGIN     3
#define ECRAN_DEPOT     4
#define ECRAN_RETRAIT   5
#define ECRAN_VIREMENT  6
#define ECRAN_MONCOMPTE 7

/* ═══════════════════════════════════════════════════════════════════
   PALETTE CYBERPUNK NEON
   ═══════════════════════════════════════════════════════════════════ */
#define COL_BG        (SDL_Color){  5,   8,  16, 255}   /* #050810 fond principal     */
#define COL_BG2       (SDL_Color){  8,  13,  26, 255}   /* #080d1a fond secondaire     */
#define COL_HEADER    (SDL_Color){  3,   6,  14, 255}   /* header ultra-sombre         */
#define COL_CARD      (SDL_Color){ 10,  16,  32, 255}   /* #0a1020 carte               */
#define COL_CARD2     (SDL_Color){ 14,  22,  44, 255}   /* carte hover                 */
#define COL_CARD3     (SDL_Color){ 18,  28,  56, 255}
#define COL_CARD4     (SDL_Color){ 22,  34,  68, 255}
#define COL_BORDER    (SDL_Color){ 26,  40,  64, 255}   /* #1a2840 bordure             */
#define COL_BORDER2   (SDL_Color){ 40,  60,  96, 255}

/* Néon Cyan — couleur principale */
#define COL_CYAN      (SDL_Color){  0, 245, 255, 255}   /* #00f5ff neon cyan           */
#define COL_CYAN2     (SDL_Color){  0, 180, 200, 255}
#define COL_CYAN_DIM  (SDL_Color){  0,  40,  50, 255}

/* Néon Magenta */
#define COL_MAGENTA   (SDL_Color){255,   0, 170, 255}   /* #ff00aa neon magenta        */
#define COL_MAGENTA2  (SDL_Color){200,   0, 130, 255}
#define COL_MAGENTA_DIM (SDL_Color){ 50,  0,  34, 255}

/* Néon Vert — succès */
#define COL_GREEN     (SDL_Color){ 57, 255,  20, 255}   /* #39ff14 neon green          */
#define COL_GREEN2    (SDL_Color){ 30, 180,  10, 255}
#define COL_GREEN_DIM (SDL_Color){  6,  40,   2, 255}

/* Néon Rouge — erreur */
#define COL_RED       (SDL_Color){255,  68, 102, 255}   /* #ff4466                     */
#define COL_RED2      (SDL_Color){200,  30,  60, 255}
#define COL_RED_DIM   (SDL_Color){ 50,   4,  14, 255}

/* Or — accent doré */
#define COL_GOLD      (SDL_Color){255, 215,   0, 255}   /* #ffd700 gold                */
#define COL_GOLD2     (SDL_Color){255, 235,  80, 255}
#define COL_GOLD3     (SDL_Color){180, 140,   0, 255}
#define COL_GOLD_DIM  (SDL_Color){ 50,  38,   0, 255}

/* Violet — secondaire */
#define COL_PURPLE    (SDL_Color){191,   0, 255, 255}   /* #bf00ff neon purple         */
#define COL_PURPLE2   (SDL_Color){140,   0, 200, 255}

/* Bleu action (alias cyan pour compatibilité) */
#define COL_BLUE      (SDL_Color){  0, 200, 255, 255}
#define COL_BLUE2     (SDL_Color){  0, 150, 200, 255}
#define COL_BLUE_DIM  (SDL_Color){  0,  30,  50, 255}

/* Textes */
#define COL_TEXT      (SDL_Color){200, 216, 240, 255}   /* #c8d8f0 texte principal     */
#define COL_TEXT2     (SDL_Color){100, 130, 180, 255}   /* texte secondaire muted      */
#define COL_TEXT3     (SDL_Color){ 50,  70, 110, 255}   /* texte très atténué          */
#define COL_WHITE     (SDL_Color){255, 255, 255, 255}
#define COL_BLACK     (SDL_Color){  0,   0,   0, 255}
/* Session */
#define COL_SESSION   (SDL_Color){  4,  20,  10, 255}
#define COL_LOGOUT    (SDL_Color){ 30,   4,  10, 255}


typedef struct {
    char  type[16];   
    float montant;
    float solde_apres;
    char  detail[64]; 
    char  date[20];
} Transaction;

typedef struct {
    char        numero[13];
    char        code_acces[5];
    float       solde;
    char        nom[64];
    char        prenom[64];
    char        naissance[16];
    char        email[128];
    Transaction history[MAX_HISTORY];
    int         nb_transactions;
} Compte;

typedef struct {
    float x, y, vx, vy;
    float alpha;
    int   size;
    int   type; 
} Particle;

#define MAX_PARTICLES 40

static Compte   comptes[MAX_COMPTES];
static int      totalComptes        = 0;
static char     compte_connecte[13] = "";
static int      login_ok            = 0;
static int      rand_seeded         = 0;
static Particle particles[MAX_PARTICLES];
static int      particles_init      = 0;

static char   msg_text[256] = "";
static int    msg_ok        = 1;
static Uint32 msg_timer     = 0;
static int    msg_icon      = 0; /* 0=check, 1=x, 2=info */

void generer_numero(char *out) {
    if (!rand_seeded) { srand((unsigned)time(NULL)); rand_seeded = 1; }
    out[0] = '1' + rand() % 9;
    for (int i = 1; i < 12; i++) out[i] = '0' + rand() % 10;
    out[12] = '\0';
}
void generer_code(char *out) {
    for (int i = 0; i < 4; i++) out[i] = '0' + rand() % 10;
    out[4] = '\0';
}
int numero_existe(const char *num) {
    for (int i = 0; i < totalComptes; i++)
        if (strcmp(comptes[i].numero, num) == 0) return 1;
    return 0;
}

/* Ajouter une transaction à l'historique */
void add_transaction(Compte *c, const char *type, float montant,
                     float solde_apres, const char *detail) {
    /* Décaler si plein */
    if (c->nb_transactions >= MAX_HISTORY) {
        for (int i = 0; i < MAX_HISTORY - 1; i++)
            c->history[i] = c->history[i + 1];
        c->nb_transactions = MAX_HISTORY - 1;
    }
    Transaction *t = &c->history[c->nb_transactions++];
    strncpy(t->type, type, 15);
    t->montant    = montant;
    t->solde_apres= solde_apres;
    strncpy(t->detail, detail ? detail : "", 63);

    /* Date actuelle */
    time_t now = time(NULL);
    struct tm *tm_info = localtime(&now);
    strftime(t->date, sizeof(t->date), "%d/%m/%Y %H:%M", tm_info);
}

void sauvegarder_csv(void) {
    FILE *f = fopen(CSV_FILE, "w");
    if (!f) return;
    fprintf(f, "Numero,CodeAcces,Solde,Nom,Prenom,DateNaissance,Email\n");
    for (int i = 0; i < totalComptes; i++)
        fprintf(f, "%s,%s,%.2f,%s,%s,%s,%s\n",
            comptes[i].numero, comptes[i].code_acces, comptes[i].solde,
            comptes[i].nom, comptes[i].prenom,
            comptes[i].naissance, comptes[i].email);
    fclose(f);
}
void charger_csv(void) {
    FILE *f = fopen(CSV_FILE, "r");
    if (!f) return;
    char line[512];
    fgets(line, sizeof(line), f);
    while (fgets(line, sizeof(line), f) && totalComptes < MAX_COMPTES) {
        Compte *c = &comptes[totalComptes];
        char *tok = strtok(line, ",");
        if (!tok) continue;
        strncpy(c->numero, tok, 12); c->numero[12] = '\0';
        tok = strtok(NULL, ","); if (!tok) continue;
        strncpy(c->code_acces, tok, 4); c->code_acces[4] = '\0';
        tok = strtok(NULL, ","); if (!tok) continue;
        c->solde = (float)atof(tok);
        tok = strtok(NULL, ","); if (!tok) continue;
        strncpy(c->nom, tok, 63);
        tok = strtok(NULL, ","); if (!tok) continue;
        strncpy(c->prenom, tok, 63);
        tok = strtok(NULL, ","); if (!tok) continue;
        strncpy(c->naissance, tok, 15);
        tok = strtok(NULL, "\n"); if (!tok) continue;
        strncpy(c->email, tok, 127);
        c->nom[strcspn(c->nom,"\r\n")]            = '\0';
        c->prenom[strcspn(c->prenom,"\r\n")]      = '\0';
        c->naissance[strcspn(c->naissance,"\r\n")]= '\0';
        c->email[strcspn(c->email,"\r\n")]         = '\0';
        c->nb_transactions = 0;
        totalComptes++;
    }
    fclose(f);
}
const char* creerCompte(const char *nom, const char *prenom,
                         const char *naissance, const char *email) {
    if (totalComptes >= MAX_COMPTES) return NULL;
    Compte *c = &comptes[totalComptes];
    do { generer_numero(c->numero); } while (numero_existe(c->numero));
    generer_code(c->code_acces);
    c->solde           = 0.0f;
    c->nb_transactions = 0;
    strncpy(c->nom,       nom,       63);
    strncpy(c->prenom,    prenom,    63);
    strncpy(c->naissance, naissance, 15);
    strncpy(c->email,     email,     127);
    totalComptes++;
    sauvegarder_csv();
    return comptes[totalComptes-1].numero;
}
Compte* chercherCompte(const char *numero) {
    for (int i = 0; i < totalComptes; i++)
        if (strcmp(comptes[i].numero, numero) == 0) return &comptes[i];
    return NULL;
}
int verifierLogin(const char *numero, const char *code) {
    Compte *c = chercherCompte(numero);
    if (!c) return 0;
    if (strcmp(c->code_acces, code) != 0) return 0;
    strncpy(compte_connecte, c->numero, 12);
    compte_connecte[12] = '\0';
    login_ok = 1;
    return 1;
}
void deconnecter(void) {
    login_ok = 0;
    compte_connecte[0] = '\0';
}

int depot(float montant) {
    if (!login_ok) return -4;
    Compte *c = chercherCompte(compte_connecte);
    if (!c) return -1;
    if (montant <= 0) return -2;
    c->solde += montant;
    add_transaction(c, "DEPOT", montant, c->solde, "");
    sauvegarder_csv();
    return 1;
}
int retrait(float montant) {
    if (!login_ok) return -4;
    Compte *c = chercherCompte(compte_connecte);
    if (!c) return -1;
    if (montant <= 0) return -2;
    if (c->solde < montant) return -3;
    c->solde -= montant;
    add_transaction(c, "RETRAIT", montant, c->solde, "");
    sauvegarder_csv();
    return 1;
}
int virement(const char *destinataire, float montant) {
    if (!login_ok) return -4;
    Compte *source = chercherCompte(compte_connecte);
    Compte *dest   = chercherCompte(destinataire);
    if (!source || !dest) return -1;
    if (montant <= 0) return -2;
    if (source->solde < montant) return -3;
    if (strcmp(source->numero, destinataire) == 0) return -5;
    source->solde -= montant;
    dest->solde   += montant;
    char detail_src[64], detail_dst[64];
    snprintf(detail_src, 64, "Vers %s", destinataire);
    snprintf(detail_dst, 64, "De %s",   source->numero);
    add_transaction(source, "VIREMENT-", montant, source->solde, detail_src);
    add_transaction(dest,   "VIREMENT+", montant, dest->solde,   detail_dst);
    sauvegarder_csv();
    return 1;
}
int supprimerCompte(void) {
    if (!login_ok) return -4;
    for (int i = 0; i < totalComptes; i++) {
        if (strcmp(comptes[i].numero, compte_connecte) == 0) {
            for (int j = i; j < totalComptes-1; j++) comptes[j] = comptes[j+1];
            totalComptes--;
            sauvegarder_csv();
            deconnecter();
            return 1;
        }
    }
    return -1;
}

void set_message(const char *txt, int ok) {
    strncpy(msg_text, txt, 255);
    msg_ok    = ok;
    msg_icon  = ok ? 0 : 1;
    msg_timer = SDL_GetTicks();
}

/* Dessine du texte simple — utilise le cache de textures */
void draw_text(SDL_Renderer *r, TTF_Font *font, const char *text,
               int x, int y, SDL_Color color) {
    if (!text || !*text) return;
    int w, h;
    SDL_Texture *t = tcache_get(r, font, text, color, &w, &h);
    if (!t) return;
    SDL_Rect rect = {x, y, w, h};
    SDL_RenderCopy(r, t, NULL, &rect);
}

/* Texte centré horizontalement */
void draw_text_centered(SDL_Renderer *r, TTF_Font *font, const char *text,
                        int cx, int y, SDL_Color color) {
    if (!text || !*text) return;
    int w; TTF_SizeUTF8(font, text, &w, NULL);
    draw_text(r, font, text, cx - w/2, y, color);
}

/* Rectangle plein */
void fill_rect(SDL_Renderer *r, SDL_Rect rect, SDL_Color c) {
    SDL_SetRenderDrawColor(r, c.r, c.g, c.b, c.a);
    SDL_RenderFillRect(r, &rect);
}

/* Rectangle arrondi rempli — algorithme scanline (pas de pixel par pixel) */
void draw_rounded_rect(SDL_Renderer *r, SDL_Rect rect, int radius, SDL_Color c) {
    if (radius <= 0) { fill_rect(r, rect, c); return; }
    if (radius > rect.w/2) radius = rect.w/2;
    if (radius > rect.h/2) radius = rect.h/2;
    SDL_SetRenderDrawColor(r, c.r, c.g, c.b, c.a);

    /* Corps central + bandes gauche/droite */
    SDL_Rect cr = {rect.x + radius, rect.y,         rect.w - 2*radius, rect.h};
    SDL_Rect lr = {rect.x,          rect.y + radius, radius,            rect.h - 2*radius};
    SDL_Rect rr = {rect.x+rect.w-radius, rect.y+radius, radius,         rect.h - 2*radius};
    SDL_RenderFillRect(r, &cr);
    SDL_RenderFillRect(r, &lr);
    SDL_RenderFillRect(r, &rr);

    /* Coins arrondis par scanlines — O(radius) au lieu de O(radius²) */
    for (int dy = 0; dy < radius; dy++) {
        int dx = (int)sqrtf((float)(radius*radius - (radius-dy)*(radius-dy)));
        /* Coin haut-gauche */
        SDL_RenderDrawLine(r, rect.x + radius - dx, rect.y + dy,
                              rect.x + radius,      rect.y + dy);
        /* Coin haut-droit */
        SDL_RenderDrawLine(r, rect.x + rect.w - radius, rect.y + dy,
                              rect.x + rect.w - radius + dx, rect.y + dy);
        /* Coin bas-gauche */
        SDL_RenderDrawLine(r, rect.x + radius - dx, rect.y + rect.h - dy - 1,
                              rect.x + radius,      rect.y + rect.h - dy - 1);
        /* Coin bas-droit */
        SDL_RenderDrawLine(r, rect.x + rect.w - radius, rect.y + rect.h - dy - 1,
                              rect.x + rect.w - radius + dx, rect.y + rect.h - dy - 1);
    }
}

/* Bordure arrondie */
void draw_rounded_border(SDL_Renderer *r, SDL_Rect rect, int radius,
                         SDL_Color c, int thickness) {
    SDL_SetRenderDrawColor(r, c.r, c.g, c.b, c.a);
    for (int t = 0; t < thickness; t++) {
        SDL_Rect inner = {rect.x+t, rect.y+t, rect.w-2*t, rect.h-2*t};
        SDL_RenderDrawRect(r, &inner);
    }
}

/* Cercle rempli — algorithme de Bresenham + scanlines, O(radius) */
void draw_filled_circle(SDL_Renderer *r, int cx, int cy, int radius, SDL_Color c) {
    SDL_SetRenderDrawColor(r, c.r, c.g, c.b, c.a);
    int x = radius, y = 0, err = 0;
    while (x >= y) {
        SDL_RenderDrawLine(r, cx - x, cy + y, cx + x, cy + y);
        SDL_RenderDrawLine(r, cx - x, cy - y, cx + x, cy - y);
        SDL_RenderDrawLine(r, cx - y, cy + x, cx + y, cy + x);
        SDL_RenderDrawLine(r, cx - y, cy - x, cx + y, cy - x);
        if (err <= 0) { y++; err += 2*y + 1; }
        else          { x--; err -= 2*x + 1; }
    }
}

/* Dégradé vertical sur un rectangle */
void draw_gradient_rect(SDL_Renderer *r, SDL_Rect rect,
                        SDL_Color top, SDL_Color bot) {
    for (int i = 0; i < rect.h; i++) {
        float t = (float)i / (float)(rect.h - 1);
        Uint8 rr = (Uint8)(top.r + t*(bot.r - top.r));
        Uint8 gg = (Uint8)(top.g + t*(bot.g - top.g));
        Uint8 bb = (Uint8)(top.b + t*(bot.b - top.b));
        SDL_SetRenderDrawColor(r, rr, gg, bb, 255);
        SDL_RenderDrawLine(r, rect.x, rect.y+i, rect.x+rect.w-1, rect.y+i);
    }
}

/* Bouton avec dégradé + bordure lumineuse + texte */
void draw_button_gradient(SDL_Renderer *r, TTF_Font *font, const char *label,
                          SDL_Rect btn, SDL_Color top, SDL_Color bot,
                          SDL_Color border, SDL_Color tc) {
    draw_gradient_rect(r, btn, top, bot);
    /* Coins arrondis par-dessus : on efface avec la couleur de fond */
    /* (approche simplifiée : on dessine les coins en couleur de fond) */
    draw_rounded_border(r, btn, 10, border, 1);
    int tw, th; TTF_SizeUTF8(font, label, &tw, &th);
    draw_text(r, font, label, btn.x+(btn.w-tw)/2, btn.y+(btn.h-th)/2, tc);
}

/* Bouton simple arrondi */
void draw_button(SDL_Renderer *r, TTF_Font *font, const char *label,
                 SDL_Rect btn, SDL_Color bg, SDL_Color tc) {
    draw_rounded_rect(r, btn, 10, bg);
    int tw, th; TTF_SizeUTF8(font, label, &tw, &th);
    draw_text(r, font, label, btn.x+(btn.w-tw)/2, btn.y+(btn.h-th)/2, tc);
}

/* Champ de saisie cyberpunk — bordure néon cyan */
void draw_input(SDL_Renderer *r, TTF_Font *flabel, TTF_Font *finput,
                const char *label, const char *value,
                int x, int y, int w, int active, Uint32 ticks, int password) {
    SDL_Rect box = {x, y, w, 46};

    /* Fond sombre */
    SDL_Color bg_col = active
        ? (SDL_Color){0, 20, 30, 255}
        : (SDL_Color){3,  8, 16, 255};
    fill_rect(r, box, bg_col);

    /* Bordure néon : cyan si actif, border dim sinon */
    SDL_Color bc = active ? COL_CYAN : COL_BORDER;
    Uint8 ba     = active ? 220 : 80;
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, bc.r, bc.g, bc.b, ba);
    SDL_RenderDrawRect(r, &box);

    /* Ligne basse lumineuse si actif */
    if (active) {
        SDL_SetRenderDrawColor(r, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 180);
        SDL_RenderDrawLine(r, x, y+45, x+w, y+45);
        /* Halo subtil */
        SDL_SetRenderDrawColor(r, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 15);
        SDL_Rect halo = {x-1, y-1, w+2, 48};
        SDL_RenderDrawRect(r, &halo);
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);

    /* Label flottant */
    SDL_Color lc = active ? COL_CYAN : COL_TEXT3;
    draw_text(r, flabel, label, x+2, y-18, lc);

    /* Valeur */
    char display[256];
    if (password && strlen(value) > 0) {
        int len = (int)strlen(value);
        for (int i = 0; i < len && i < 255; i++) display[i] = '*';
        display[len] = '\0';
    } else {
        strncpy(display, value, 255); display[255] = '\0';
    }
    draw_text(r, finput, display, x+12, y+12, COL_TEXT);

    /* Curseur clignotant néon */
    if (active && (ticks/500)%2 == 0) {
        int tw = 0;
        if (strlen(display) > 0) TTF_SizeUTF8(finput, display, &tw, NULL);
        SDL_SetRenderDrawColor(r, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 255);
        SDL_RenderDrawLine(r, x+12+tw+2, y+8, x+12+tw+2, y+38);
    }
}

/* Séparateur avec dégradé — batch en 3 segments au lieu de point par point */
void draw_separator(SDL_Renderer *r, int y, int x1, int x2) {
    int mid = (x1 + x2) / 2;
    /* Segment gauche : monte en alpha */
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 50);
    SDL_RenderDrawLine(r, x1, y, mid - (mid-x1)/2, y);
    SDL_SetRenderDrawColor(r, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 100);
    SDL_RenderDrawLine(r, mid - (mid-x1)/2, y, mid, y);
    /* Segment droit : descend en alpha */
    SDL_SetRenderDrawColor(r, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 100);
    SDL_RenderDrawLine(r, mid, y, mid + (x2-mid)/2, y);
    SDL_SetRenderDrawColor(r, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 50);
    SDL_RenderDrawLine(r, mid + (x2-mid)/2, y, x2, y);
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}

/* Message flash premium */
void draw_message(SDL_Renderer *r, TTF_Font *font, TTF_Font *fsmall, Uint32 ticks) {
    if (!strlen(msg_text)) return;
    Uint32 elapsed = ticks - msg_timer;
    if (elapsed > 4500) { msg_text[0] = '\0'; return; }
    Uint8 alpha = (elapsed > 3700) ? (Uint8)(255*(1.0f-(float)(elapsed-3700)/800.0f)) : 255;

    SDL_Color bg = msg_ok
        ? (SDL_Color){8, 42, 28, alpha}
        : (SDL_Color){50, 10, 10, alpha};
    SDL_Color tc = msg_ok
        ? (SDL_Color){20, 210, 150, alpha}
        : (SDL_Color){240, 70,  70, alpha};

    int mw = W - 80;
    SDL_Rect box  = {40, H - 72, mw, 52};

    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, 0, 0, 0, alpha/2);
    SDL_Rect shadow = {42, H-70, mw, 52};
    SDL_RenderFillRect(r, &shadow);

    draw_rounded_rect(r, box, 14, bg);
    SDL_SetRenderDrawColor(r, tc.r, tc.g, tc.b, alpha);
    SDL_RenderDrawRect(r, &box);

    /* Icône */
    const char *icon = msg_ok ? " [OK] " : " [!!] ";
    draw_text(r, font, icon, 60, H-58, tc);

    draw_text(r, font, msg_text, 120, H-58, tc);
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}

/* Carte stat cyberpunk — fond sombre + trait néon en haut + bas */
void draw_stat_card(SDL_Renderer *r, TTF_Font *flabel, TTF_Font *fval,
                    TTF_Font *ficon,
                    const char *icon, const char *label, const char *val,
                    SDL_Rect rect, SDL_Color accent) {
    (void)ficon; (void)icon;

    /* Fond */
    fill_rect(r, rect, (SDL_Color){6, 16, 30, 255});

    /* Bordure fine */
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, accent.r, accent.g, accent.b, 60);
    SDL_RenderDrawRect(r, &rect);

    /* Trait néon en haut */
    SDL_SetRenderDrawColor(r, accent.r, accent.g, accent.b, 220);
    SDL_Rect top = {rect.x, rect.y, rect.w, 2};
    SDL_RenderFillRect(r, &top);

    /* Trait néon en bas */
    SDL_SetRenderDrawColor(r, accent.r, accent.g, accent.b, 80);
    SDL_Rect bot = {rect.x, rect.y+rect.h-1, rect.w, 1};
    SDL_RenderFillRect(r, &bot);

    /* Coin coupé haut-droit (effet cyberpunk) */
    SDL_SetRenderDrawColor(r, accent.r, accent.g, accent.b, 140);
    for (int k = 0; k < 10; k++)
        SDL_RenderDrawLine(r, rect.x+rect.w-10+k, rect.y+k,
                              rect.x+rect.w, rect.y+k);

    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);

    /* Label */
    draw_text(r, flabel, label, rect.x+10, rect.y+10, COL_TEXT3);
    /* Valeur néon */
    SDL_Color vc = {accent.r, accent.g, accent.b, 255};
    draw_text(r, fval,   val,   rect.x+10, rect.y+34, vc);
}

void init_particles(void) {
    if (particles_init) return;
    if (!rand_seeded) { srand((unsigned)time(NULL)); rand_seeded = 1; }
    for (int i = 0; i < MAX_PARTICLES; i++) {
        particles[i].x     = (float)(rand() % W);
        particles[i].y     = (float)(rand() % H);
        particles[i].vx    = ((float)(rand()%100)/100.0f - 0.5f) * 0.4f;
        particles[i].vy    = ((float)(rand()%100)/100.0f - 0.5f) * 0.3f;
        particles[i].alpha = (float)(rand()%60 + 20);
        particles[i].size  = rand()%3 + 1;
        particles[i].type  = rand()%2;
    }
    particles_init = 1;
}
void update_particles(void) {
    for (int i = 0; i < MAX_PARTICLES; i++) {
        particles[i].x += particles[i].vx;
        particles[i].y += particles[i].vy;
        if (particles[i].x < 0)  particles[i].x = W;
        if (particles[i].x > W)  particles[i].x = 0;
        if (particles[i].y < 0)  particles[i].y = H;
        if (particles[i].y > H)  particles[i].y = 0;
    }
}
void draw_particles(SDL_Renderer *r) {
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    for (int i = 0; i < MAX_PARTICLES; i++) {
        int px = (int)particles[i].x;
        int py = (int)particles[i].y;
        int  s = particles[i].size;
        Uint8 a = (Uint8)particles[i].alpha;
        if (particles[i].type == 0) {
            /* Losange */
            SDL_SetRenderDrawColor(r, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, a);
            SDL_RenderDrawPoint(r, px, py-s);
            SDL_RenderDrawPoint(r, px-s, py);
            SDL_RenderDrawPoint(r, px+s, py);
            SDL_RenderDrawPoint(r, px, py+s);
        } else {
            /* Carré */
            SDL_SetRenderDrawColor(r, COL_BLUE.r, COL_BLUE.g, COL_BLUE.b, a);
            SDL_Rect sq = {px-s, py-s, s*2, s*2};
            SDL_RenderFillRect(r, &sq);
        }
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}

void draw_hex_grid(SDL_Renderer *r) {
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, 60, 66, 110, 18);
    int step = 60;
    for (int gy = NAV_H; gy < H; gy += step) {
        int offset = ((gy / step) % 2) * (step / 2);
        for (int gx = -step + offset; gx < W + step; gx += step) {
            /* Hexagone simplifié (6 lignes) */
            int s = 26;
            int pts_x[] = {gx, gx+s, gx+s, gx, gx-s, gx-s, gx};
            int pts_y[] = {gy-s*2/3, gy-s/3, gy+s/3, gy+s*2/3, gy+s/3, gy-s/3, gy-s*2/3};
            for (int k = 0; k < 6; k++)
                SDL_RenderDrawLine(r, pts_x[k], pts_y[k], pts_x[k+1], pts_y[k+1]);
        }
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}


void draw_bank_card(SDL_Renderer *r, TTF_Font *flabel, TTF_Font *fval,
                    TTF_Font *fsmall, Compte *c, int x, int y, int w, int h) {
    /* Ombre portée */
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, 0,0,0,80);
    for (int i = 1; i <= 6; i++) {
        SDL_Rect sh = {x+i, y+i, w, h};
        SDL_RenderFillRect(r, &sh);
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);

    /* Corps de la carte : dégradé bleu-violet */
    SDL_Color card_top = {28, 32, 80, 255};
    SDL_Color card_bot = {60, 20, 100, 255};
    SDL_Rect card_rect = {x, y, w, h};
    draw_gradient_rect(r, card_rect, card_top, card_bot);
    draw_rounded_border(r, card_rect, 14, COL_BORDER2, 1);

    /* Motif décoratif : deux cercles transparents — Bresenham au lieu de pixel par pixel */
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    /* Grand cercle rempli translucide */
    SDL_SetRenderDrawColor(r, 255, 255, 255, 8);
    { int R2=80, bx2=x+w-60, by2=y+h-30, ex=R2, ey=0, err=0;
      while(ex>=ey){
        SDL_RenderDrawLine(r,bx2-ex,by2+ey,bx2+ex,by2+ey);
        SDL_RenderDrawLine(r,bx2-ex,by2-ey,bx2+ex,by2-ey);
        SDL_RenderDrawLine(r,bx2-ey,by2+ex,bx2+ey,by2+ex);
        SDL_RenderDrawLine(r,bx2-ey,by2-ex,bx2+ey,by2-ex);
        if(err<=0){ey++;err+=2*ey+1;}else{ex--;err-=2*ex+1;}
      }
    }
    SDL_SetRenderDrawColor(r, 255, 255, 255, 6);
    { int R2=60, bx2=x+w-30, by2=y+h-50, ex=R2, ey=0, err=0;
      while(ex>=ey){
        SDL_RenderDrawLine(r,bx2-ex,by2+ey,bx2+ex,by2+ey);
        SDL_RenderDrawLine(r,bx2-ex,by2-ey,bx2+ex,by2-ey);
        SDL_RenderDrawLine(r,bx2-ey,by2+ex,bx2+ey,by2+ex);
        SDL_RenderDrawLine(r,bx2-ey,by2-ex,bx2+ey,by2-ex);
        if(err<=0){ey++;err+=2*ey+1;}else{ex--;err-=2*ex+1;}
      }
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);

    /* Bande lumineuse en haut */
    SDL_SetRenderDrawColor(r, 255, 255, 255, 15);
    SDL_Rect shine = {x, y, w, 4};
    SDL_RenderFillRect(r, &shine);

    /* Puce (rectangle doré) */
    SDL_Rect chip = {x+20, y+28, 42, 32};
    draw_rounded_rect(r, chip, 4, (SDL_Color){200, 160, 30, 255});
    SDL_SetRenderDrawColor(r, 180, 140, 20, 255);
    SDL_RenderDrawLine(r, chip.x+14, chip.y, chip.x+14, chip.y+chip.h);
    SDL_RenderDrawLine(r, chip.x+28, chip.y, chip.x+28, chip.y+chip.h);
    SDL_RenderDrawLine(r, chip.x, chip.y+10, chip.x+chip.w, chip.y+10);
    SDL_RenderDrawLine(r, chip.x, chip.y+22, chip.x+chip.w, chip.y+22);

    /* Réseau (anneaux dorés à droite) — Bresenham cercle creux */
    SDL_SetRenderDrawColor(r, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, 160);
    int cx1 = x+w-36, cx2 = x+w-20, cy_c = y+28;
    { int R=16;
      for (int pass=0; pass<2; pass++) {
        int bx3 = pass==0 ? cx1 : cx2;
        int ex=R, ey=0, err=0;
        while(ex>=ey){
            SDL_RenderDrawPoint(r,bx3+ex,cy_c+ey); SDL_RenderDrawPoint(r,bx3-ex,cy_c+ey);
            SDL_RenderDrawPoint(r,bx3+ex,cy_c-ey); SDL_RenderDrawPoint(r,bx3-ex,cy_c-ey);
            SDL_RenderDrawPoint(r,bx3+ey,cy_c+ex); SDL_RenderDrawPoint(r,bx3-ey,cy_c+ex);
            SDL_RenderDrawPoint(r,bx3+ey,cy_c-ex); SDL_RenderDrawPoint(r,bx3-ey,cy_c-ex);
            if(err<=0){ey++;err+=2*ey+1;}else{ex--;err-=2*ex+1;}
        }
      }
    }

    /* Numéro de carte (format groupes de 4) */
    char num_fmt[20] = "";
    if (strlen(c->numero) >= 12) {
        snprintf(num_fmt, sizeof(num_fmt), "%c%c%c%c  %c%c%c%c  %c%c%c%c",
            c->numero[0], c->numero[1], c->numero[2], c->numero[3],
            c->numero[4], c->numero[5], c->numero[6], c->numero[7],
            c->numero[8], c->numero[9], c->numero[10],c->numero[11]);
    }
    draw_text(r, fval, num_fmt, x+20, y+76, (SDL_Color){210,220,255,255});

    /* Titulaire */
    draw_text(r, fsmall, "TITULAIRE", x+20, y+h-40, (SDL_Color){150,158,200,255});
    char fullname[130];
    snprintf(fullname, sizeof(fullname), "%s %s",
             c->prenom[0] ? c->prenom : "?",
             c->nom[0] ? c->nom : "?");
    draw_text(r, flabel, fullname, x+20, y+h-24, (SDL_Color){220,228,255,255});

    /* Solde en haut à droite */
    draw_text(r, fsmall, "SOLDE", x+w-120, y+h-40, (SDL_Color){150,158,200,255});
    char solde_s[32];
    snprintf(solde_s, sizeof(solde_s), "%.2f EUR", c->solde);
    SDL_Color sc = c->solde >= 0 ? COL_GREEN : COL_RED;
    draw_text(r, flabel, solde_s, x+w-120, y+h-24, sc);

    /* Logo banque */
    draw_text(r, flabel, "BankSim", x+w-90, y+8, (SDL_Color){230,210,70,200});
    draw_text(r, fsmall, "ULTRA",   x+w-68, y+24, (SDL_Color){180,160,50,160});
}

/* ── Mini graphique historique (sparkline) ───────────────────────────────── */
void draw_sparkline(SDL_Renderer *r, Compte *c, int x, int y, int w, int h) {
    if (!c || c->nb_transactions < 2) {
        SDL_SetRenderDrawColor(r, COL_TEXT3.r, COL_TEXT3.g, COL_TEXT3.b, 100);
        SDL_RenderDrawLine(r, x, y+h/2, x+w, y+h/2);
        return;
    }

    /* Trouver min/max */
    float mn = c->history[0].solde_apres;
    float mx = mn;
    for (int i = 1; i < c->nb_transactions; i++) {
        if (c->history[i].solde_apres < mn) mn = c->history[i].solde_apres;
        if (c->history[i].solde_apres > mx) mx = c->history[i].solde_apres;
    }
    if (mx - mn < 1.0f) mx = mn + 1.0f;

    float step_x = (float)w / (c->nb_transactions - 1);

    /* Remplissage sous la courbe */
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    for (int i = 0; i < c->nb_transactions - 1; i++) {
        float p1y = y + h - h * (c->history[i].solde_apres - mn) / (mx - mn);
        float p2y = y + h - h * (c->history[i+1].solde_apres - mn) / (mx - mn);
        float p1x = x + i * step_x;
        float p2x = x + (i+1) * step_x;
        for (int lx = (int)p1x; lx < (int)p2x; lx++) {
            float t  = (lx - p1x) / (p2x - p1x);
            float ly = p1y + t*(p2y - p1y);
            SDL_SetRenderDrawColor(r, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 30);
            SDL_RenderDrawLine(r, lx, (int)ly, lx, y+h);
        }
    }

    /* Ligne de la courbe */
    SDL_SetRenderDrawColor(r, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 220);
    for (int i = 0; i < c->nb_transactions - 1; i++) {
        int x1 = x + (int)(i * step_x);
        int y1 = y + h - (int)(h * (c->history[i].solde_apres - mn) / (mx - mn));
        int x2 = x + (int)((i+1) * step_x);
        int y2 = y + h - (int)(h * (c->history[i+1].solde_apres - mn) / (mx - mn));
        SDL_RenderDrawLine(r, x1, y1, x2, y2);
        /* Point */
        SDL_SetRenderDrawColor(r, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 255);
        SDL_Rect dot = {x2-2, y2-2, 4, 4};
        SDL_RenderFillRect(r, &dot);
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}

/* Indicateur PIN visuel — cercle creux via Bresenham, sans trigonométrie */
void draw_pin_indicator(SDL_Renderer *r, int cx, int y, int len, int max_len) {
    int spacing = 28;
    int total_w = (max_len - 1) * spacing;
    int start_x = cx - total_w / 2;
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    for (int i = 0; i < max_len; i++) {
        int px = start_x + i * spacing;
        if (i < len) {
            draw_filled_circle(r, px, y, 8, COL_GOLD);
        } else {
            /* Cercle creux — Bresenham */
            SDL_SetRenderDrawColor(r, COL_BORDER2.r, COL_BORDER2.g, COL_BORDER2.b, 200);
            int rad = 8, ex = rad, ey = 0, err = 0;
            while (ex >= ey) {
                SDL_RenderDrawPoint(r, px+ex, y+ey); SDL_RenderDrawPoint(r, px-ex, y+ey);
                SDL_RenderDrawPoint(r, px+ex, y-ey); SDL_RenderDrawPoint(r, px-ex, y-ey);
                SDL_RenderDrawPoint(r, px+ey, y+ex); SDL_RenderDrawPoint(r, px-ey, y+ex);
                SDL_RenderDrawPoint(r, px+ey, y-ex); SDL_RenderDrawPoint(r, px-ey, y-ex);
                if (err <= 0) { ey++; err += 2*ey+1; }
                else          { ex--; err -= 2*ex+1; }
            }
        }
    }
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
}

/* ── Barre de session cyberpunk ─────────────────────────────────────────── */
void draw_session_bar(SDL_Renderer *r, TTF_Font *fsmall, TTF_Font *fbtn,
                      int *logout_btn_x) {
    *logout_btn_x = -1;
    if (!login_ok) {
        /* Affichage "NON CONNECTE" discret */
        draw_text(r, fsmall, "NON CONNECTE", W-150, 30, COL_TEXT3);
        return;
    }
    Compte *c = chercherCompte(compte_connecte);
    if (!c) return;

    SDL_Rect bar = {W - 360, 4, 350, 78};
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    fill_rect(r, bar, (SDL_Color){3, 14, 8, 230});
    SDL_SetRenderDrawColor(r, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 90);
    SDL_RenderDrawRect(r, &bar);
    /* Ligne néon verte en haut */
    SDL_SetRenderDrawColor(r, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 200);
    SDL_RenderDrawLine(r, bar.x, bar.y, bar.x+bar.w, bar.y);
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);

    /* Point pulsant */
    draw_filled_circle(r, W-350, 24, 5, COL_GREEN);

    /* Nom */
    char session[96];
    snprintf(session, sizeof(session), "%s %s", c->prenom, c->nom);
    draw_text(r, fbtn, session, W-338, 10, COL_GREEN);

    /* Numéro */
    char num_s[24];
    snprintf(num_s, sizeof(num_s), "N DEG %s", c->numero);
    draw_text(r, fsmall, num_s, W-338, 32, COL_TEXT3);

    /* Solde */
    char solde_s[32];
    snprintf(solde_s, sizeof(solde_s), "%.2f EUR", c->solde);
    draw_text(r, fbtn, solde_s, W-338, 52, COL_GOLD);

    /* Bouton déconnexion */
    SDL_Rect btn_out = {W-96, 30, 82, 28};
    *logout_btn_x = W-96;
    fill_rect(r, btn_out, (SDL_Color){30, 4, 10, 255});
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
    SDL_SetRenderDrawColor(r, COL_RED.r, COL_RED.g, COL_RED.b, 140);
    SDL_RenderDrawRect(r, &btn_out);
    SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
    draw_text_centered(r, fsmall, "QUITTER", W-55, 37, COL_RED);
}

/* ── Bouton de navigation cyberpunk ─────────────────────────────────────── */
void draw_nav_button(SDL_Renderer *r, TTF_Font *font,
                     const char *label, int x, int y, int w, int selected) {
    SDL_Rect btn = {x, y, w, 34};
    if (selected) {
        /* Fond cyan translucide */
        fill_rect(r, btn, (SDL_Color){0, 50, 60, 255});
        SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
        SDL_SetRenderDrawColor(r, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 200);
        SDL_RenderDrawRect(r, &btn);
        /* Trait cyan en bas */
        SDL_SetRenderDrawColor(r, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 255);
        SDL_RenderDrawLine(r, x, y+33, x+w, y+33);
        SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
        /* Texte sombre sur fond néon */
        draw_text_centered(r, font, label, x+w/2, y+(34-12)/2, (SDL_Color){0, 10, 14, 255});
    } else {
        fill_rect(r, btn, (SDL_Color){5, 10, 20, 255});
        SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_BLEND);
        SDL_SetRenderDrawColor(r, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 80);
        SDL_RenderDrawRect(r, &btn);
        SDL_SetRenderDrawBlendMode(r, SDL_BLENDMODE_NONE);
        draw_text_centered(r, font, label, x+w/2, y+(34-12)/2, COL_TEXT3);
    }
}

int main(int argc, char *argv[]) {
	
    (void)argc; (void)argv;

    SDL_Init(SDL_INIT_VIDEO);
    TTF_Init();

    SDL_Window *window = SDL_CreateWindow(
        "BankSim ULTRA — Simulateur Bancaire ",
        SDL_WINDOWPOS_CENTERED, SDL_WINDOWPOS_CENTERED, W, H, 0);
    SDL_Renderer *renderer = SDL_CreateRenderer(window, -1,
        SDL_RENDERER_ACCELERATED | SDL_RENDERER_PRESENTVSYNC);
    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);

    /* Polices */
    const char *fp = "arial.ttf";
    TTF_Font *f_title = TTF_OpenFont(fp, 24);
    TTF_Font *f_label = TTF_OpenFont(fp, 12);
    TTF_Font *f_input = TTF_OpenFont(fp, 17);
    TTF_Font *f_btn   = TTF_OpenFont(fp, 15);
    TTF_Font *f_small = TTF_OpenFont(fp, 12);
    TTF_Font *f_big   = TTF_OpenFont(fp, 30);
    TTF_Font *f_card  = TTF_OpenFont(fp, 16);
    TTF_Font *f_huge  = TTF_OpenFont(fp, 36);

    if (!f_title||!f_label||!f_input||!f_btn||!f_small||!f_big||!f_card||!f_huge) {
        printf("Erreur police : %s\n", TTF_GetError());
        return 1;
    }

    charger_csv();
    init_particles();

    /* ── États ── */
    int ecran        = ECRAN_ACCUEIL;
    int scroll       = 0;
    int active_field = 0;
    int creer_field  = 0;
    int confirm_supp = 0;
    int logout_btn_x = -1;

    char input_numero[13]      = "";
    char input_code[5]         = "";
    char input_montant[20]     = "";
    char input_destinataire[13]= "";
    char inp_nom[64]           = "";
    char inp_prenom[64]        = "";
    char inp_nais[16]          = "";
    char inp_email[128]        = "";
    char last_num[13]          = "";
    char last_code[5]          = "";

    SDL_StartTextInput();
    int running = 1;
    SDL_Event event;

    /* Contenu navigation */
    const char *nav_labels[] = {
        "Accueil","Comptes","Ouvrir","Connexion",
        "Depot","Retrait","Virement","Mon Compte"
    };
    int nav_ecrans[] = {
        ECRAN_ACCUEIL, ECRAN_LISTE, ECRAN_CREER, ECRAN_LOGIN,
        ECRAN_DEPOT,   ECRAN_RETRAIT, ECRAN_VIREMENT, ECRAN_MONCOMPTE
    };
    int nav_n = 8;

    /*Boucle principale */
    while (running) {
        Uint32 ticks = SDL_GetTicks();
        tcache_frame++; /* Incrémenter le compteur LRU du cache */

        /* Événements */
        while (SDL_PollEvent(&event)) {
            if (event.type == SDL_QUIT) running = 0;

            if (event.type == SDL_MOUSEWHEEL && ecran == ECRAN_LISTE)
                scroll -= event.wheel.y * 30;
            if (scroll < 0) scroll = 0;

            if (event.type == SDL_MOUSEBUTTONDOWN) {
                int mx = event.button.x, my = event.button.y;

                /* Déconnexion */
                if (login_ok && logout_btn_x > 0 &&
                    mx >= logout_btn_x && mx <= logout_btn_x+74 &&
                    my >= 28 && my <= 58) {
                    deconnecter();
                    ecran = ECRAN_ACCUEIL;
                    set_message("Deconnexion reussie. A bientot !", 1);
                    input_numero[0] = '\0'; input_code[0] = '\0';
                    continue;
                }

                /* Navigation */
                int nw = (W - 20) / nav_n - 3;
                for (int i = 0; i < nav_n; i++) {
                    int nx = 10 + i*(nw+3);
                    if (mx >= nx && mx <= nx+nw && my >= 90 && my <= 126) {
                        ecran = nav_ecrans[i];
                        scroll = 0; active_field = 0; creer_field = 0;
                        confirm_supp = 0;
                        input_montant[0] = '\0';
                        input_destinataire[0] = '\0';
                        last_num[0] = '\0'; last_code[0] = '\0';
                    }
                }

                /* Login clics */
                if (ecran == ECRAN_LOGIN) {
                    int bx = (W-460)/2, fw = 460;
                    if (mx>=bx && mx<=bx+fw && my>=230 && my<=284) active_field=0;
                    if (mx>=bx && mx<=bx+fw && my>=320 && my<=374) active_field=1;
                    SDL_Rect btn = {W/2-130, 410, 260, 56};
                    if (mx>=btn.x && mx<=btn.x+btn.w && my>=btn.y && my<=btn.y+btn.h) {
                        if (verifierLogin(input_numero, input_code)) {
                            set_message("Connexion reussie ! Bienvenue.", 1);
                            input_numero[0]='\0'; input_code[0]='\0';
                            ecran = ECRAN_ACCUEIL;
                        } else {
                            set_message("Numero ou code incorrect !", 0);
                            input_code[0]='\0';
                        }
                    }
                }

                /* Créer  */
                if (ecran == ECRAN_CREER) {
                    int bx = 80, fw = W-160;
                    int fy[] = {210, 290, 370, 450};
                    for (int i = 0; i < 4; i++)
                        if (mx>=bx && mx<=bx+fw && my>=fy[i] && my<=fy[i]+54)
                            creer_field = i;
                    SDL_Rect btn = {W/2-140, 530, 280, 56};
                    if (mx>=btn.x && mx<=btn.x+btn.w && my>=btn.y && my<=btn.y+btn.h) {
                        if (!strlen(inp_nom)||!strlen(inp_prenom))
                            set_message("Nom et prenom sont obligatoires !", 0);
                        else if (!strlen(inp_email))
                            set_message("Adresse email obligatoire !", 0);
                        else {
                            const char *num = creerCompte(inp_nom,inp_prenom,inp_nais,inp_email);
                            if (num) {
                                Compte *cc = chercherCompte(num);
                                strncpy(last_num, num, 12);
                                if (cc) strncpy(last_code, cc->code_acces, 4);
                                char buf[160];
                                snprintf(buf, sizeof(buf),
                                    "Compte %s cree ! Code : %s  (conservez-le !)", num, last_code);
                                set_message(buf, 1);
                                inp_nom[0]=inp_prenom[0]=inp_nais[0]=inp_email[0]='\0';
                                creer_field=0;
                            } else set_message("Limite de comptes atteinte !", 0);
                        }
                    }
                }

                /* Dépôt */
                if (ecran == ECRAN_DEPOT && login_ok) {
                    SDL_Rect btn = {W/2-140, 340, 280, 56};
                    if (mx>=btn.x && mx<=btn.x+btn.w && my>=btn.y && my<=btn.y+btn.h) {
                        int res = depot(atof(input_montant));
                        if (res==1) set_message("Depot effectue avec succes !", 1);
                        else if (res==-2) set_message("Montant invalide !", 0);
                        else set_message("Erreur lors du depot.", 0);
                        input_montant[0]='\0';
                    }
                }

                /*  Retrait  */
                if (ecran == ECRAN_RETRAIT && login_ok) {
                    SDL_Rect btn = {W/2-140, 340, 280, 56};
                    if (mx>=btn.x && mx<=btn.x+btn.w && my>=btn.y && my<=btn.y+btn.h) {
                        int res = retrait(atof(input_montant));
                        if (res==1) set_message("Retrait effectue avec succes !", 1);
                        else if (res==-2) set_message("Montant invalide !", 0);
                        else if (res==-3) set_message("Solde insuffisant !", 0);
                        else set_message("Erreur lors du retrait.", 0);
                        input_montant[0]='\0';
                    }
                }

                /*  Virement */
                if (ecran == ECRAN_VIREMENT && login_ok) {
                    int bx=80, fw=W-160;
                    if (mx>=bx && mx<=bx+fw && my>=248 && my<=302) active_field=0;
                    if (mx>=bx && mx<=bx+fw && my>=338 && my<=392) active_field=1;
                    SDL_Rect btn = {W/2-140, 420, 280, 56};
                    if (mx>=btn.x && mx<=btn.x+btn.w && my>=btn.y && my<=btn.y+btn.h) {
                        int res = virement(input_destinataire, atof(input_montant));
                        if (res==1) set_message("Virement effectue avec succes !", 1);
                        else if (res==-1) set_message("Compte destinataire introuvable !", 0);
                        else if (res==-2) set_message("Montant invalide !", 0);
                        else if (res==-3) set_message("Solde insuffisant !", 0);
                        else if (res==-5) set_message("Virement vers soi-meme impossible !", 0);
                        else set_message("Erreur de virement.", 0);
                        input_destinataire[0]='\0'; input_montant[0]='\0';
                    }
                }

                /* Mon Compte */
                if (ecran == ECRAN_MONCOMPTE && login_ok) {
                    SDL_Rect btn_supp = {W/2-130, H-120, 260, 48};
                    if (mx>=btn_supp.x && mx<=btn_supp.x+btn_supp.w &&
                        my>=btn_supp.y && my<=btn_supp.y+btn_supp.h) {
                        if (!confirm_supp) {
                            confirm_supp=1;
                            set_message("Cliquez a nouveau pour confirmer la suppression !", 0);
                        } else {
                            if (supprimerCompte()==1) {
                                set_message("Compte supprime definitivement.", 1);
                                ecran=ECRAN_ACCUEIL; confirm_supp=0;
                            }
                        }
                    }
                }
            }

            /* Clavier */
            if (event.type == SDL_KEYDOWN) {
                if (event.key.keysym.sym == SDLK_RETURN || event.key.keysym.sym == SDLK_TAB) {
                    if (ecran==ECRAN_LOGIN)   active_field=(active_field+1)%2;
                    if (ecran==ECRAN_CREER)   creer_field=(creer_field+1)%4;
                    if (ecran==ECRAN_VIREMENT&&login_ok) active_field=(active_field+1)%2;
                }
                if (event.key.keysym.sym == SDLK_BACKSPACE) {
                    char *t = NULL;
                    if (ecran==ECRAN_LOGIN) t=(active_field==0)?input_numero:input_code;
                    if ((ecran==ECRAN_DEPOT||ecran==ECRAN_RETRAIT)&&login_ok) t=input_montant;
                    if (ecran==ECRAN_VIREMENT&&login_ok)
                        t=(active_field==0)?input_destinataire:input_montant;
                    if (ecran==ECRAN_CREER) {
                        char *fields[]={inp_nom,inp_prenom,inp_nais,inp_email};
                        t=fields[creer_field];
                    }
                    if (t) { int l=strlen(t); if(l>0) t[l-1]='\0'; }
                }
            }

            if (event.type == SDL_TEXTINPUT) {
                char c = event.text.text[0];
                if (ecran==ECRAN_LOGIN) {
                    if (active_field==0&&c>='0'&&c<='9'&&strlen(input_numero)<12)
                        strncat(input_numero, event.text.text, 1);
                    if (active_field==1&&c>='0'&&c<='9'&&strlen(input_code)<4)
                        strncat(input_code, event.text.text, 1);
                }
                if ((ecran==ECRAN_DEPOT||ecran==ECRAN_RETRAIT)&&login_ok&&
                    ((c>='0'&&c<='9')||c=='.')&&strlen(input_montant)<14)
                    strncat(input_montant, event.text.text, 1);
                if (ecran==ECRAN_VIREMENT&&login_ok) {
                    if (active_field==0&&c>='0'&&c<='9'&&strlen(input_destinataire)<12)
                        strncat(input_destinataire, event.text.text, 1);
                    if (active_field==1&&((c>='0'&&c<='9')||c=='.')&&strlen(input_montant)<14)
                        strncat(input_montant, event.text.text, 1);
                }
                if (ecran==ECRAN_CREER) {
                    if (creer_field==0&&strlen(inp_nom)<63)    strncat(inp_nom,event.text.text,1);
                    if (creer_field==1&&strlen(inp_prenom)<63) strncat(inp_prenom,event.text.text,1);
                    if (creer_field==2) {
                        int l=strlen(inp_nais);
                        if (c>='0'&&c<='9'&&l<10){
                            if(l==2||l==5) strncat(inp_nais,"/", 1);
                            strncat(inp_nais,event.text.text, 1);
                        }
                    }
                    if (creer_field==3&&strlen(inp_email)<127) strncat(inp_email,event.text.text,1);
                }
            }
        }

        /* ══════════════════════════════════════════════════════════════
           RENDU
           ══════════════════════════════════════════════════════════════ */
        update_particles();

        /* Fond ultra-sombre */
        SDL_SetRenderDrawColor(renderer, COL_BG.r, COL_BG.g, COL_BG.b, 255);
        SDL_RenderClear(renderer);

        /* Particules de fond */
        draw_particles(renderer);

        /* Grille hexagonale subtile */
        draw_hex_grid(renderer);

        /* ── En-tête cyberpunk ── */
        SDL_Rect hdr = {0, 0, W, 86};
        fill_rect(renderer, hdr, (SDL_Color){2, 6, 14, 255});

        /* Ligne néon cyan en bas du header (animée avec scanh) */
        SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
        SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 200);
        SDL_RenderDrawLine(renderer, 0, 85, W, 85);
        SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 80);
        SDL_RenderDrawLine(renderer, 0, 86, W, 86);
        SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);

        /* Logo */
        draw_text(renderer, f_big,  "BANKSIM ULTRA", 72, 14, COL_CYAN);
        draw_text(renderer, f_small, "SIMULATEUR BANCAIRE ", 74, 52, COL_TEXT3);

        /* Session bar */
        draw_session_bar(renderer, f_small, f_btn, &logout_btn_x);

        /* ── Navigation cyberpunk ── */
        /* Fond nav */
        SDL_Rect nav_bg = {0, 86, W, 36};
        fill_rect(renderer, nav_bg, (SDL_Color){4, 8, 18, 255});

        int nw = (W - 20) / nav_n - 2;
        for (int i = 0; i < nav_n; i++) {
            int nx = 10 + i*(nw+2);
            int sel = (ecran == nav_ecrans[i]);
            draw_nav_button(renderer, f_small, nav_labels[i], nx, 86, nw, sel);
            /* Badge vert "Mon Compte" si connecté */
            if (i==7 && login_ok && !sel) {
                draw_filled_circle(renderer, nx+nw-6, 90, 3, COL_GREEN);
            }
        }

        /* Zone de contenu */
        int cy_start = NAV_H + 12;

        /* ════════════════════════════════════════════════════════════
           ÉCRAN ACCUEIL — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_ACCUEIL) {
            /* Titre avec séparateur néon */
            draw_text(renderer, f_title, "[ TABLEAU DE BORD ]", 24, cy_start, COL_CYAN);
            SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 60);
            SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

            float total_solde = 0;
            for (int i = 0; i < totalComptes; i++) total_solde += comptes[i].solde;

            /* 4 cartes stat néon */
            int cw = (W - 52) / 4 - 4;
            char v0[32], v1[32], v2[32], v3[32];
            snprintf(v0, 32, "%d", totalComptes);
            snprintf(v1, 32, "%.0f EUR", total_solde);
            snprintf(v2, 32, login_ok ? "ACTIVE" : "OFFLINE");
            snprintf(v3, 32, "Data.csv");

            SDL_Color acc[] = {COL_CYAN, COL_GREEN, login_ok?COL_GREEN:COL_TEXT3, COL_GOLD};
            const char *lb[] = {"COMPTES ACTIFS","MASSE MONETAIRE","SESSION","STOCKAGE"};
            char *vl[] = {v0,v1,v2,v3};
            for (int i = 0; i < 4; i++) {
                SDL_Rect card = {24 + i*(cw+6), cy_start+36, cw, 80};
                draw_stat_card(renderer, f_small, f_btn, f_btn,
                               "", lb[i], vl[i], card, acc[i]);
            }

            /* Carte bancaire ou bandeau bienvenue */
            if (login_ok) {
                Compte *cc = chercherCompte(compte_connecte);
                if (cc) {
                    draw_bank_card(renderer, f_card, f_card, f_small,
                                   cc, 24, cy_start+130, 420, 148);

                    /* Sparkline à droite */
                    SDL_Rect spark_bg = {460, cy_start+130, W-484, 148};
                    fill_rect(renderer, spark_bg, (SDL_Color){6,16,30,255});
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                    SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 120);
                    SDL_RenderDrawRect(renderer, &spark_bg);
                    SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 180);
                    SDL_Rect spark_top = {460, cy_start+130, W-484, 2};
                    SDL_RenderFillRect(renderer, &spark_top);
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                    draw_text(renderer, f_small, "EVOLUTION DU SOLDE", 476, cy_start+140, COL_TEXT3);
                    draw_sparkline(renderer, cc, 470, cy_start+162, W-504, 100);
                }
            } else {
                /* Bandeau bienvenue cyberpunk */
                SDL_Rect welcome = {24, cy_start+130, W-48, 80};
                fill_rect(renderer, welcome, (SDL_Color){4, 14, 26, 255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 60);
                SDL_RenderDrawRect(renderer, &welcome);
                SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 180);
                SDL_Rect wt = {24, cy_start+130, W-48, 2};
                SDL_RenderFillRect(renderer, &wt);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text_centered(renderer, f_title, "BIENVENUE CHEZ BANKSIM ULTRA",
                                   W/2, cy_start+148, COL_CYAN);
                draw_text_centered(renderer, f_btn,
                                   "Connectez-vous via l'onglet CONNEXION pour acceder a vos services",
                                   W/2, cy_start+180, COL_TEXT3);
            }

            /* Guide */
            SDL_Rect guide = {24, cy_start+294, W-48, 200};
            fill_rect(renderer, guide, (SDL_Color){6, 12, 22, 255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, 50);
            SDL_RenderDrawRect(renderer, &guide);
            SDL_SetRenderDrawColor(renderer, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, 180);
            SDL_Rect gt = {24, cy_start+294, W-48, 2};
            SDL_RenderFillRect(renderer, &gt);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);

            draw_text(renderer, f_btn, "// GUIDE D'UTILISATION RAPIDE",
                      44, cy_start+304, COL_GOLD);
            SDL_SetRenderDrawColor(renderer, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, 40);
            SDL_RenderDrawLine(renderer, 44, cy_start+324, W-44, cy_start+324);

            const char *tips[] = {
                " [1] OUVRIR    : Renseignez vos informations pour creer un nouveau compte bancaire",
                " [2] CONNEXION : Numero de compte (12 chiffres) + code secret (4 chiffres)",
                " [3] DEPOT / RETRAIT : Mouvements de fonds sur votre compte connecte",
                " [4] VIREMENT  : Transfert securise vers un autre compte (numero requis)",
                " [5] MON COMPTE: Historique des transactions, carte virtuelle et gestion",
                " [i] Toutes les donnees sont sauvegardees automatiquement dans Data.csv",
            };
            for (int i = 0; i < 6; i++)
                draw_text(renderer, f_small, tips[i], 42, cy_start+332+i*24, COL_TEXT3);
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN LISTE — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_LISTE) {
            draw_text(renderer, f_title, "[ LISTE DES COMPTES ]", 24, cy_start, COL_MAGENTA);
            SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 60);
            SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

            if (totalComptes == 0) {
                draw_text_centered(renderer, f_btn, "> AUCUN COMPTE ENREGISTRE — BASE DE DONNEES VIDE",
                                   W/2, cy_start+160, COL_TEXT3);
            } else {
                /* En-tête tableau néon */
                SDL_Rect hdr2 = {20, cy_start+36, W-40, 28};
                fill_rect(renderer, hdr2, (SDL_Color){0, 20, 30, 255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 120);
                SDL_RenderDrawRect(renderer, &hdr2);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text(renderer, f_label, "N COMPTE",   38, cy_start+46, COL_MAGENTA);
                draw_text(renderer, f_label, "CODE",      200, cy_start+46, COL_MAGENTA);
                draw_text(renderer, f_label, "TITULAIRE", 270, cy_start+46, COL_MAGENTA);
                draw_text(renderer, f_label, "EMAIL",     505, cy_start+46, COL_MAGENTA);
                draw_text(renderer, f_label, "NAISSANCE", 760, cy_start+46, COL_MAGENTA);
                draw_text(renderer, f_label, "SOLDE",     940, cy_start+46, COL_MAGENTA);

                int y0 = cy_start+70, rh = 40;
                int max_scroll = totalComptes*rh - (H - NAV_H - 100);
                if (max_scroll < 0) max_scroll = 0;
                if (scroll > max_scroll) scroll = max_scroll;

                for (int i = 0; i < totalComptes; i++) {
                    int y = y0 + i*rh - scroll;
                    if (y < NAV_H+40 || y > H-60) continue;

                    SDL_Color row_bg = i%2==0
                        ? (SDL_Color){6,14,26,255}
                        : (SDL_Color){8,18,34,255};
                    SDL_Rect row = {20, y, W-40, rh-3};
                    fill_rect(renderer, row, row_bg);

                    /* Barre latérale néon selon solde */
                    SDL_Color lc = comptes[i].solde >= 0 ? COL_GREEN : COL_RED;
                    SDL_Rect ind = {20, y, 3, rh-3};
                    SDL_SetRenderDrawColor(renderer, lc.r, lc.g, lc.b, 255);
                    SDL_RenderFillRect(renderer, &ind);

                    /* Surlignage compte connecté */
                    if (login_ok && strcmp(comptes[i].numero, compte_connecte)==0) {
                        SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                        SDL_SetRenderDrawColor(renderer, COL_GOLD.r,COL_GOLD.g,COL_GOLD.b,20);
                        SDL_RenderFillRect(renderer, &row);
                        SDL_SetRenderDrawColor(renderer, COL_GOLD.r,COL_GOLD.g,COL_GOLD.b,100);
                        SDL_RenderDrawRect(renderer, &row);
                        SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                    }

                    draw_text(renderer, f_small, comptes[i].numero, 38, y+11, COL_TEXT);
                    draw_text(renderer, f_small, "****",            200, y+11, COL_TEXT3);

                    char full[130];
                    snprintf(full, sizeof(full), "%s %s",
                             comptes[i].prenom, comptes[i].nom);
                    draw_text(renderer, f_small, full, 270, y+11, COL_TEXT);

                    char em[34];
                    strncpy(em, comptes[i].email, 30); em[30]='\0';
                    if (strlen(comptes[i].email)>30) strcat(em,"...");
                    draw_text(renderer, f_small, em, 505, y+11, COL_TEXT3);

                    draw_text(renderer, f_small,
                              strlen(comptes[i].naissance)?comptes[i].naissance:"—",
                              760, y+11, COL_TEXT3);

                    char buf[32];
                    snprintf(buf, sizeof(buf), "%.2f EUR", comptes[i].solde);
                    draw_text(renderer, f_small, buf, 940, y+11, lc);
                }
            }
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN CRÉER — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_CREER) {
            draw_text(renderer, f_title, "[ NOUVEAU COMPTE ]", 24, cy_start, COL_MAGENTA);
            SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 60);
            SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

            /* Carte formulaire */
            SDL_Rect form = {60, cy_start+36, W-120, 340};
            fill_rect(renderer, form, (SDL_Color){6,10,20,255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 60);
            SDL_RenderDrawRect(renderer, &form);
            SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 180);
            SDL_Rect fm_top = {60, cy_start+36, W-120, 2};
            SDL_RenderFillRect(renderer, &fm_top);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);

            int bx = 100, fw = W - 200;
            draw_input(renderer, f_label, f_input, "NOM *",
                       inp_nom, bx, cy_start+74, fw, creer_field==0, ticks, 0);
            draw_input(renderer, f_label, f_input, "PRENOM *",
                       inp_prenom, bx, cy_start+148, fw, creer_field==1, ticks, 0);
            draw_input(renderer, f_label, f_input, "DATE DE NAISSANCE (JJ/MM/AAAA)",
                       inp_nais, bx, cy_start+222, fw, creer_field==2, ticks, 0);
            draw_input(renderer, f_label, f_input, "ADRESSE EMAIL *",
                       inp_email, bx, cy_start+296, fw, creer_field==3, ticks, 0);

            /* Bouton néon magenta */
            SDL_Rect btn = {W/2-160, cy_start+386, 320, 48};
            fill_rect(renderer, btn, (SDL_Color){40,0,20,255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 180);
            SDL_RenderDrawRect(renderer, &btn);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
            draw_text_centered(renderer, f_btn, "[ CREER LE COMPTE ]",
                W/2, cy_start+400, COL_MAGENTA);

            draw_text_centered(renderer, f_small,
                "> Un numero unique (12 chiffres) et un code secret (4 chiffres) seront generes",
                W/2, cy_start+448, COL_TEXT3);

            if (strlen(last_num) > 0) {
                SDL_Rect card = {60, cy_start+464, W-120, 72};
                fill_rect(renderer, card, (SDL_Color){2, 20, 10, 255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 120);
                SDL_RenderDrawRect(renderer, &card);
                SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 200);
                SDL_Rect ct = {60, cy_start+464, W-120, 2};
                SDL_RenderFillRect(renderer, &ct);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text_centered(renderer, f_label,
                    "COMPTE CREE AVEC SUCCES — CONSERVEZ CES INFORMATIONS",
                    W/2, cy_start+474, COL_GREEN);
                char buf[160];
                snprintf(buf, sizeof(buf),
                    "NUMERO : %s     CODE SECRET : %s", last_num, last_code);
                draw_text_centered(renderer, f_btn, buf, W/2, cy_start+500, COL_GOLD);
            }
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN LOGIN — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_LOGIN) {
            draw_text(renderer, f_title, "[ AUTHENTIFICATION ]", 24, cy_start, COL_CYAN);
            SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 60);
            SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

            /* Carte formulaire centrée */
            int bx = (W-480)/2, fw = 480;
            SDL_Rect form = {bx-20, cy_start+36, fw+40, 320};
            fill_rect(renderer, form, (SDL_Color){0,14,20,255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 60);
            SDL_RenderDrawRect(renderer, &form);
            SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 200);
            SDL_Rect flt = {bx-20, cy_start+36, fw+40, 2};
            SDL_RenderFillRect(renderer, &flt);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);

            draw_text_centered(renderer, f_label,
                "> ENTREZ VOTRE NUMERO DE COMPTE ET CODE SECRET",
                W/2, cy_start+50, COL_TEXT3);

            draw_input(renderer, f_label, f_input,
                       "NUMERO DE COMPTE (12 CHIFFRES)",
                       input_numero, bx, cy_start+78, fw, active_field==0, ticks, 0);
            draw_input(renderer, f_label, f_input,
                       "CODE SECRET (4 CHIFFRES)",
                       input_code, bx, cy_start+158, fw, active_field==1, ticks, 1);

            /* Indicateur PIN néon */
            draw_text_centered(renderer, f_small, "CODE SAISI :", W/2, cy_start+228, COL_TEXT3);
            int pin_len = (int)strlen(input_code);
            int spacing = 32, total_pw = 3*spacing;
            int start_px = W/2 - total_pw/2;
            for (int i = 0; i < 4; i++) {
                int px = start_px + i*spacing;
                if (i < pin_len)
                    draw_filled_circle(renderer, px, cy_start+248, 9, COL_GOLD);
                else {
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                    SDL_SetRenderDrawColor(renderer, COL_CYAN.r, COL_CYAN.g, COL_CYAN.b, 120);
                    int rad=9, ex=rad, ey=0, err=0;
                    while(ex>=ey){
                        SDL_RenderDrawPoint(renderer,px+ex,cy_start+248+ey);
                        SDL_RenderDrawPoint(renderer,px-ex,cy_start+248+ey);
                        SDL_RenderDrawPoint(renderer,px+ex,cy_start+248-ey);
                        SDL_RenderDrawPoint(renderer,px-ex,cy_start+248-ey);
                        SDL_RenderDrawPoint(renderer,px+ey,cy_start+248+ex);
                        SDL_RenderDrawPoint(renderer,px-ey,cy_start+248+ex);
                        SDL_RenderDrawPoint(renderer,px+ey,cy_start+248-ex);
                        SDL_RenderDrawPoint(renderer,px-ey,cy_start+248-ex);
                        if(err<=0){ey++;err+=2*ey+1;}else{ex--;err-=2*ex+1;}
                    }
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                }
            }

            /* Bouton connexion néon vert */
            SDL_Rect btn = {W/2-150, cy_start+272, 300, 48};
            fill_rect(renderer, btn, (SDL_Color){2,20,6,255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 180);
            SDL_RenderDrawRect(renderer, &btn);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
            draw_text_centered(renderer, f_btn, "[ ACCEDER AU SYSTEME ]",
                W/2, cy_start+286, COL_GREEN);

            /* Astuce */
            SDL_Rect tip = {bx, cy_start+334, fw, 38};
            fill_rect(renderer, tip, (SDL_Color){4,8,16,255});
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
            SDL_SetRenderDrawColor(renderer, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 80);
            SDL_RenderDrawRect(renderer, &tip);
            SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
            draw_text_centered(renderer, f_small,
                "> Retrouvez votre numero et code sur le recepisse de creation de compte",
                W/2, cy_start+347, COL_TEXT3);

            if (login_ok)
                draw_text_centered(renderer, f_btn,
                    "> VOUS ETES DEJA CONNECTE(E).", W/2, cy_start+386, COL_GREEN);
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN DÉPÔT — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_DEPOT) {
            if (!login_ok) {
                draw_text_centered(renderer, f_title, "[ ACCES REFUSE ]", W/2, cy_start+80, COL_RED);
                draw_text_centered(renderer, f_btn, "> Connectez-vous via l'onglet CONNEXION",
                                   W/2, cy_start+120, COL_TEXT3);
            } else {
                draw_text(renderer, f_title, "[ DEPOT DE FONDS ]", 24, cy_start, COL_GREEN);
                SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 60);
                SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

                Compte *cc = chercherCompte(compte_connecte);
                if (cc) {
                    SDL_Rect info = {60, cy_start+38, W-120, 46};
                    fill_rect(renderer, info, (SDL_Color){2,16,6,255});
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                    SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 120);
                    SDL_RenderDrawRect(renderer, &info);
                    SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 200);
                    SDL_Rect it = {60, cy_start+38, W-120, 2};
                    SDL_RenderFillRect(renderer, &it);
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                    char msg[100];
                    snprintf(msg, sizeof(msg), "COMPTE : %s   —   SOLDE ACTUEL : %.2f EUR",
                             cc->numero, cc->solde);
                    draw_text_centered(renderer, f_btn, msg, W/2, cy_start+54, COL_GREEN);
                }

                draw_input(renderer, f_label, f_input, "MONTANT A DEPOSER (EUR)",
                           input_montant, (W-480)/2, cy_start+110, 480, 1, ticks, 0);

                SDL_Rect btn = {W/2-160, cy_start+186, 320, 46};
                fill_rect(renderer, btn, (SDL_Color){2,20,6,255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_GREEN.r, COL_GREEN.g, COL_GREEN.b, 180);
                SDL_RenderDrawRect(renderer, &btn);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text_centered(renderer, f_btn, "[ VALIDER LE DEPOT ]",
                    W/2, cy_start+200, COL_GREEN);

                SDL_Rect quick = {60, cy_start+254, W-120, 90};
                fill_rect(renderer, quick, (SDL_Color){4,10,18,255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 60);
                SDL_RenderDrawRect(renderer, &quick);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text(renderer, f_small, "> Depot minimum : 0.01 EUR", 80, cy_start+266, COL_TEXT3);
                draw_text(renderer, f_small, "> Aucune limite maximale", 80, cy_start+288, COL_TEXT3);
                draw_text(renderer, f_small, "> Sauvegarde automatique apres chaque operation", 80, cy_start+310, COL_TEXT3);
            }
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN RETRAIT — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_RETRAIT) {
            if (!login_ok) {
                draw_text_centered(renderer, f_title, "[ ACCES REFUSE ]", W/2, cy_start+80, COL_RED);
                draw_text_centered(renderer, f_btn, "> Connectez-vous via l'onglet CONNEXION",
                                   W/2, cy_start+120, COL_TEXT3);
            } else {
                draw_text(renderer, f_title, "[ RETRAIT DE FONDS ]", 24, cy_start, COL_RED);
                SDL_SetRenderDrawColor(renderer, COL_RED.r, COL_RED.g, COL_RED.b, 60);
                SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

                Compte *cc = chercherCompte(compte_connecte);
                if (cc) {
                    SDL_Rect info = {60, cy_start+38, W-120, 46};
                    fill_rect(renderer, info, (SDL_Color){20,2,8,255});
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                    SDL_SetRenderDrawColor(renderer, COL_RED.r, COL_RED.g, COL_RED.b, 120);
                    SDL_RenderDrawRect(renderer, &info);
                    SDL_SetRenderDrawColor(renderer, COL_RED.r, COL_RED.g, COL_RED.b, 200);
                    SDL_Rect it = {60, cy_start+38, W-120, 2};
                    SDL_RenderFillRect(renderer, &it);
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                    char msg[100];
                    snprintf(msg, sizeof(msg), "COMPTE : %s   —   SOLDE DISPONIBLE : %.2f EUR",
                             cc->numero, cc->solde);
                    draw_text_centered(renderer, f_btn, msg, W/2, cy_start+54,
                                       cc->solde>0?COL_RED:(SDL_Color){255,100,120,255});
                }

                draw_input(renderer, f_label, f_input, "MONTANT A RETIRER (EUR)",
                           input_montant, (W-480)/2, cy_start+110, 480, 1, ticks, 0);

                SDL_Rect btn = {W/2-160, cy_start+186, 320, 46};
                fill_rect(renderer, btn, (SDL_Color){20,2,8,255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_RED.r, COL_RED.g, COL_RED.b, 180);
                SDL_RenderDrawRect(renderer, &btn);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text_centered(renderer, f_btn, "[ VALIDER LE RETRAIT ]",
                    W/2, cy_start+200, COL_RED);

                SDL_Rect quick = {60, cy_start+254, W-120, 90};
                fill_rect(renderer, quick, (SDL_Color){4,10,18,255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_BORDER.r, COL_BORDER.g, COL_BORDER.b, 60);
                SDL_RenderDrawRect(renderer, &quick);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text(renderer, f_small, "> Retrait refuse si solde insuffisant", 80, cy_start+266, COL_TEXT3);
                draw_text(renderer, f_small, "> Montant minimum : 0.01 EUR", 80, cy_start+288, COL_TEXT3);
                draw_text(renderer, f_small, "> Sauvegarde automatique apres chaque operation", 80, cy_start+310, COL_TEXT3);
            }
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN VIREMENT — cyberpunk
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_VIREMENT) {
            if (!login_ok) {
                draw_text_centered(renderer, f_title, "[ ACCES REFUSE ]", W/2, cy_start+80, COL_RED);
                draw_text_centered(renderer, f_btn, "> Connectez-vous via l'onglet CONNEXION",
                                   W/2, cy_start+120, COL_TEXT3);
            } else {
                draw_text(renderer, f_title, "[ VIREMENT SECURISE ]", 24, cy_start, COL_MAGENTA);
                SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 60);
                SDL_RenderDrawLine(renderer, 24, cy_start+26, W-24, cy_start+26);

                Compte *cc = chercherCompte(compte_connecte);
                if (cc) {
                    SDL_Rect info = {60, cy_start+38, W-120, 46};
                    fill_rect(renderer, info, (SDL_Color){20,0,16,255});
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                    SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 120);
                    SDL_RenderDrawRect(renderer, &info);
                    SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 200);
                    SDL_Rect it = {60, cy_start+38, W-120, 2};
                    SDL_RenderFillRect(renderer, &it);
                    SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                    char msg[100];
                    snprintf(msg, sizeof(msg), "SOURCE : %s   —   DISPONIBLE : %.2f EUR",
                             cc->numero, cc->solde);
                    draw_text_centered(renderer, f_btn, msg, W/2, cy_start+54, COL_MAGENTA);
                }

                int bx=80, fw=W-160;
                draw_input(renderer, f_label, f_input,
                           "NUMERO DU COMPTE DESTINATAIRE (12 CHIFFRES)",
                           input_destinataire, bx, cy_start+110, fw,
                           active_field==0, ticks, 0);

                /* Flèche néon magenta */
                int ax = W/2, ay = cy_start+182;
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 160);
                SDL_RenderDrawLine(renderer, ax-28, ay, ax+28, ay);
                SDL_RenderDrawLine(renderer, ax+16, ay-8, ax+28, ay);
                SDL_RenderDrawLine(renderer, ax+16, ay+8, ax+28, ay);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);

                draw_input(renderer, f_label, f_input,
                           "MONTANT A VIRER (EUR)",
                           input_montant, bx, cy_start+194, fw,
                           active_field==1, ticks, 0);

                SDL_Rect btn = {W/2-160, cy_start+270, 320, 46};
                fill_rect(renderer, btn, (SDL_Color){20,0,16,255});
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_BLEND);
                SDL_SetRenderDrawColor(renderer, COL_MAGENTA.r, COL_MAGENTA.g, COL_MAGENTA.b, 180);
                SDL_RenderDrawRect(renderer, &btn);
                SDL_SetRenderDrawBlendMode(renderer, SDL_BLENDMODE_NONE);
                draw_text_centered(renderer, f_btn, "[ INITIER LE VIREMENT ]",
                    W/2, cy_start+284, COL_MAGENTA);

                draw_text_centered(renderer, f_small,
                    "> Tab ou Entree pour passer d'un champ a l'autre",
                    W/2, cy_start+334, COL_TEXT3);
            }
        }

        /* ════════════════════════════════════════════════════════════
           ÉCRAN MON COMPTE
           ════════════════════════════════════════════════════════════ */
        if (ecran == ECRAN_MONCOMPTE) {
            if (!login_ok) {
                draw_text_centered(renderer, f_title, "Acces refuse", W/2, cy_start+100, COL_RED);
                draw_text_centered(renderer, f_btn, "Connectez-vous via l'onglet Connexion",
                                   W/2, cy_start+140, COL_TEXT2);
            } else {
                Compte *cc = chercherCompte(compte_connecte);
                draw_text_centered(renderer, f_title, "Mon Compte", W/2, cy_start, COL_TEXT);
                draw_separator(renderer, cy_start+28, 40, W-40);

                if (cc) {
                    /* Côté gauche : carte + infos */
                    draw_bank_card(renderer, f_card, f_card, f_small,
                                   cc, 24, cy_start+40, 380, 150);

                    /* Infos détaillées */
                    SDL_Rect det = {24, cy_start+204, 380, 210};
                    draw_rounded_rect(renderer, det, 14, COL_CARD);
                    SDL_SetRenderDrawColor(renderer, COL_PURPLE.r, COL_PURPLE.g, COL_PURPLE.b, 150);
                    SDL_Rect det_top = {24, cy_start+204, 380, 3};
                    SDL_RenderFillRect(renderer, &det_top);

                    /* Avatar */
                    int avx = 50, avy = cy_start+230;
                    SDL_Color av_cols[] = {COL_BLUE, COL_GREEN, COL_PURPLE, COL_GOLD};
                    int av_idx = (cc->prenom[0] + cc->nom[0]) % 4;
                    draw_filled_circle(renderer, avx, avy, 22, av_cols[av_idx]);
                    char initials[3] = {cc->prenom[0], cc->nom[0], '\0'};
                    draw_text_centered(renderer, f_btn, initials, avx, avy-8, COL_WHITE);

                    int ix = 82, iy = cy_start+214, lh = 32;
                    char buf[200];

                    draw_text(renderer, f_small, "Titulaire", ix, iy, COL_TEXT2);
                    snprintf(buf, sizeof(buf), "%s %s", cc->prenom, cc->nom);
                    draw_text(renderer, f_btn, buf, ix, iy+14, COL_TEXT);

                    draw_text(renderer, f_small, "Numero", ix, iy+lh, COL_TEXT2);
                    draw_text(renderer, f_btn, cc->numero, ix, iy+lh+14, COL_GOLD);

                    draw_text(renderer, f_small, "Email", ix, iy+lh*2, COL_TEXT2);
                    draw_text(renderer, f_btn, cc->email, ix, iy+lh*2+14, COL_TEXT);

                    draw_text(renderer, f_small, "Naissance", ix, iy+lh*3, COL_TEXT2);
                    draw_text(renderer, f_btn,
                              strlen(cc->naissance)?cc->naissance:"—",
                              ix, iy+lh*3+14, COL_TEXT);

                    draw_text(renderer, f_small, "Code", ix, iy+lh*4, COL_TEXT2);
                    draw_text(renderer, f_btn, "****", ix, iy+lh*4+14, COL_TEXT3);

                    /* Solde grand */
                    SDL_Rect solde_b = {24, cy_start+424, 380, 60};
                    draw_gradient_rect(renderer, solde_b,
                        (SDL_Color){8,40,26,255}, (SDL_Color){4,24,16,255});
                    draw_rounded_border(renderer, solde_b, 10, COL_GREEN, 1);
                    draw_text_centered(renderer, f_small, "SOLDE DISPONIBLE",
                                       24+190, cy_start+432, COL_TEXT2);
                    snprintf(buf, sizeof(buf), "%.2f EUR", cc->solde);
                    draw_text_centered(renderer, f_title, buf,
                                       24+190, cy_start+450, COL_GREEN);

                    /* ── Historique à droite ── */
                    SDL_Rect hist_bg = {420, cy_start+40, W-444, 444};
                    draw_rounded_rect(renderer, hist_bg, 14, COL_CARD);
                    SDL_SetRenderDrawColor(renderer, COL_GOLD.r, COL_GOLD.g, COL_GOLD.b, 100);
                    SDL_Rect hist_top = {420, cy_start+40, W-444, 3};
                    SDL_RenderFillRect(renderer, &hist_top);

                    draw_text(renderer, f_btn, "Historique des transactions",
                              436, cy_start+52, COL_GOLD);
                    draw_separator(renderer, cy_start+76, 436, W-28);

                    if (cc->nb_transactions == 0) {
                        draw_text_centered(renderer, f_small, "Aucune transaction pour ce compte.",
                                           420 + (W-444)/2, cy_start+240, COL_TEXT2);
                    } else {
                        /* En-têtes */
                        draw_text(renderer, f_label, "TYPE",   438, cy_start+84, COL_TEXT2);
                        draw_text(renderer, f_label, "DATE",   530, cy_start+84, COL_TEXT2);
                        draw_text(renderer, f_label, "DETAIL", 680, cy_start+84, COL_TEXT2);
                        draw_text(renderer, f_label, "MONTANT",840, cy_start+84, COL_TEXT2);
                        draw_text(renderer, f_label, "SOLDE",  970, cy_start+84, COL_TEXT2);

                        int max_show = 10;
                        int start_i = cc->nb_transactions - max_show;
                        if (start_i < 0) start_i = 0;

                        for (int i = start_i; i < cc->nb_transactions; i++) {
                            Transaction *tr = &cc->history[i];
                            int row_idx = i - start_i;
                            int ty = cy_start + 100 + row_idx * 34;

                            SDL_Rect row = {428, ty, W-456, 30};
                            SDL_Color rb = row_idx%2==0 ? COL_CARD2 : COL_CARD3;
                            draw_rounded_rect(renderer, row, 4, rb);

                            /* Couleur selon type */
                            SDL_Color tc2 = COL_TEXT;
                            SDL_Color mc  = COL_TEXT;
                            if (strncmp(tr->type,"DEPOT",5)==0)      { tc2=COL_GREEN;  mc=COL_GREEN;  }
                            if (strncmp(tr->type,"RETRAIT",7)==0)     { tc2=COL_RED;    mc=COL_RED;    }
                            if (strncmp(tr->type,"VIREMENT-",9)==0)   { tc2=COL_BLUE;   mc=COL_RED;    }
                            if (strncmp(tr->type,"VIREMENT+",9)==0)   { tc2=COL_BLUE;   mc=COL_GREEN;  }

                            /* Indicateur latéral */
                            SDL_SetRenderDrawColor(renderer, tc2.r, tc2.g, tc2.b, 200);
                            SDL_Rect ind2 = {428, ty, 3, 30};
                            SDL_RenderFillRect(renderer, &ind2);

                            draw_text(renderer, f_small, tr->type,   438, ty+8, tc2);
                            draw_text(renderer, f_small, tr->date,   530, ty+8, COL_TEXT2);

                            char det[28];
                            strncpy(det, tr->detail, 24); det[24]='\0';
                            if (strlen(tr->detail)>24) strcat(det,"...");
                            draw_text(renderer, f_small, det,        680, ty+8, COL_TEXT2);

                            char am[32];
                            snprintf(am, sizeof(am), "%.2f EUR", tr->montant);
                            draw_text(renderer, f_small, am,         840, ty+8, mc);

                            char sl[32];
                            snprintf(sl, sizeof(sl), "%.2f", tr->solde_apres);
                            draw_text(renderer, f_small, sl,         970, ty+8, COL_TEXT2);
                        }
                    }

                    /* Bouton suppression */
                    SDL_Rect btn_supp = {W/2-130, H-116, 260, 48};
                    SDL_Color sc2 = confirm_supp ? COL_RED : COL_CARD3;
                    draw_rounded_rect(renderer, btn_supp, 10, sc2);
                    SDL_SetRenderDrawColor(renderer,
                        COL_RED.r, COL_RED.g, COL_RED.b, confirm_supp ? 255 : 120);
                    SDL_RenderDrawRect(renderer, &btn_supp);
                    draw_text_centered(renderer, f_btn,
                        confirm_supp ? "Confirmer la suppression definitive ?"
                                     : "Supprimer mon compte",
                        W/2, H-100, COL_RED);
                }
            }
        }

        /* ── Message flash ── */
        draw_message(renderer, f_btn, f_small, ticks);

        SDL_RenderPresent(renderer);

        /* ── Cap 60 FPS — évite de brûler le CPU (VSync peut être absent) ── */
        {
            Uint32 elapsed = SDL_GetTicks() - ticks;
            if (elapsed < 16) SDL_Delay(16 - elapsed);
        }
    }

    /* Nettoyage */
    tcache_flush();
    SDL_StopTextInput();
    TTF_CloseFont(f_title);
    TTF_CloseFont(f_label);
    TTF_CloseFont(f_input);
    TTF_CloseFont(f_btn);
    TTF_CloseFont(f_small);
    TTF_CloseFont(f_big);
    TTF_CloseFont(f_card);
    TTF_CloseFont(f_huge);
    TTF_Quit();
    SDL_DestroyRenderer(renderer);
    SDL_DestroyWindow(window);
    SDL_Quit();
    return EXIT_SUCCESS;
