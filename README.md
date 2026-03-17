# Lucrarea de laborator nr. 4 – Plugin WordPress: USM Notes

## 1. Cum a fost rulat proiectul

WordPress este instalat local cu XAMPP, fișierele aflate în `D:\xampp\htdocs\`. Am pornit Apache și MySQL din XAMPP Control Panel și am accesat panoul de administrare la `http://localhost/wp-admin`.

Am navigat în `D:\xampp\htdocs\wp-content\plugins\` și am creat un folder nou numit `usm-notes`. În acest folder am creat manual două fișiere: `usm-notes.php` (fișierul principal al pluginului) și `usm-notes.css` (stilurile pentru shortcode).

Modul de depanare era deja activat în `wp-config.php` din laboratorul anterior:
```php
define('WP_DEBUG', true);
```

După crearea fișierelor, am mers în **Plugins → Installed Plugins**, am găsit **USM Notes** și am apăsat **Activate**. Pluginul a devenit activ fără erori, iar în meniul din stânga al admin-ului a apărut secțiunea **Notite**.

Pentru testare am creat 6 notițe cu priorități și date diferite, am creat pagina **All Notes** și am inserat shortcode-urile cerute.

---

## 2. Descrierea lucrării de laborator

Scopul lucrării a fost crearea unui plugin WordPress care extinde funcționalitatea de bază a CMS-ului prin adăugarea unui Custom Post Type, a unei taxonomii personalizate, a unui metabox cu validare și a unui shortcode pentru afișarea datelor pe frontend.

Pluginul **USM Notes** adaugă o secțiune de notițe cu priorități și date de reamintire. Toate funcționalitățile sunt implementate într-un singur fișier principal `usm-notes.php`, structurat în 6 secțiuni clare.

**Fișiere create:**

| Fișier | Rol |
|---|---|
| `usm-notes.php` | Fișierul principal cu toată logica pluginului |
| `usm-notes.css` | Stilurile CSS pentru lista de notițe afișată prin shortcode |

---

## 3. Documentație pentru plugin

### Structura directorului

```
usm-notes/
├── usm-notes.php   ← fișierul principal al pluginului
└── usm-notes.css   ← stilurile pentru shortcode
```

---

### `usm-notes.php`

#### Metadatele pluginului

Comentariul de la începutul fișierului este citit de WordPress pentru a înregistra pluginul. Fără blocul `Plugin Name`, fișierul nu apare în `Plugins → Installed Plugins`.

```php
<?php
/**
 * Plugin Name: USM Notes
 * Plugin URI: https://localhost
 * Description: Plugin educational care adauga o sectiune de notite cu prioritati si date de reamintire.
 * Version: 1.0
 * Author: Student USM
 * Author URI: https://localhost
 * License: GPL2
 */

if (!defined('ABSPATH')) exit;
```

Linia `if (!defined('ABSPATH')) exit;` previne accesul direct la fișier din browser, o practică standard de securitate în dezvoltarea WordPress.

---

#### Secțiunea 1 — Custom Post Type „Notite"

Am înregistrat CPT-ul `usm_note` cu suport pentru titlu, editor, autor și miniatură. Parametrul `has_archive` activează o pagină de arhivă automată la URL-ul `/notite/`, iar `menu_icon` setează pictograma din admin.

```php
function usm_notes_register_cpt() {
    $labels = array(
        'name'               => 'Notite',
        'singular_name'      => 'Notita',
        'add_new'            => 'Adauga notita',
        'add_new_item'       => 'Adauga notita noua',
        'edit_item'          => 'Editeaza notita',
        'new_item'           => 'Notita noua',
        'view_item'          => 'Vezi notita',
        'search_items'       => 'Cauta notite',
        'not_found'          => 'Nu s-au gasit notite',
        'not_found_in_trash' => 'Nu s-au gasit notite in cos',
        'all_items'          => 'Toate notitele',
        'menu_name'          => 'Notite',
    );

    $args = array(
        'labels'       => $labels,
        'public'       => true,
        'has_archive'  => true,
        'supports'     => array('title', 'editor', 'author', 'thumbnail'),
        'menu_icon'    => 'dashicons-sticky',
        'show_in_rest' => true,
        'rewrite'      => array('slug' => 'notite'),
    );

    register_post_type('usm_note', $args);
}
add_action('init', 'usm_notes_register_cpt');
```

---

#### Secțiunea 2 — Taxonomie personalizată „Prioritate"

Taxonomia `usm_priority` este ierarhică (precum categoriile WordPress, nu precum tag-urile) și e legată de CPT-ul `usm_note`. Am folosit termenii **high**, **medium**, **low** ca slug-uri pentru a putea filtra prin shortcode.

```php
function usm_notes_register_taxonomy() {
    $labels = array(
        'name'          => 'Prioritati',
        'singular_name' => 'Prioritate',
        'search_items'  => 'Cauta prioritati',
        'all_items'     => 'Toate prioritatile',
        'edit_item'     => 'Editeaza prioritatea',
        'update_item'   => 'Actualizeaza prioritatea',
        'add_new_item'  => 'Adauga prioritate noua',
        'new_item_name' => 'Nume prioritate noua',
        'menu_name'     => 'Prioritati',
    );

    $args = array(
        'labels'       => $labels,
        'hierarchical' => true,
        'public'       => true,
        'show_in_rest' => true,
        'rewrite'      => array('slug' => 'prioritate'),
    );

    register_taxonomy('usm_priority', 'usm_note', $args);
}
add_action('init', 'usm_notes_register_taxonomy');
```

---

#### Secțiunea 3 — Metabox „Data de reamintire"

Am adăugat un metabox în panoul lateral al editorului CPT-ului. Câmpul este de tip `date` (HTML5), marcat ca `required`. La salvare am implementat două validări: câmpul nu poate fi gol și data nu poate fi în trecut. Erorile sunt afișate cu `set_transient()` și șterse după afișare. Nonce-ul protejează împotriva atacurilor CSRF.

```php
function usm_notes_add_metabox() {
    add_meta_box(
        'usm_notes_due_date',
        'Data de reamintire',
        'usm_notes_metabox_html',
        'usm_note',
        'side',
        'high'
    );
}
add_action('add_meta_boxes', 'usm_notes_add_metabox');

function usm_notes_metabox_html($post) {
    $value = get_post_meta($post->ID, '_usm_due_date', true);
    wp_nonce_field('usm_notes_save_meta', 'usm_notes_nonce');
    ?>
    <p>
        <label for="usm_due_date"><strong>Data de reamintire:</strong></label><br>
        <input
            type="date"
            id="usm_due_date"
            name="usm_due_date"
            value="<?php echo esc_attr($value); ?>"
            required
            style="width:100%; margin-top:5px;"
        >
    </p>
    <?php
    $error = get_transient('usm_notes_error_' . $post->ID);
    if ($error) {
        echo '<p style="color:red;">' . esc_html($error) . '</p>';
        delete_transient('usm_notes_error_' . $post->ID);
    }
}

function usm_notes_save_meta($post_id) {
    if (!isset($_POST['usm_notes_nonce']) ||
        !wp_verify_nonce($_POST['usm_notes_nonce'], 'usm_notes_save_meta')) {
        return;
    }

    if (defined('DOING_AUTOSAVE') && DOING_AUTOSAVE) return;
    if (!current_user_can('edit_post', $post_id)) return;

    if (!isset($_POST['usm_due_date']) || $_POST['usm_due_date'] === '') {
        set_transient('usm_notes_error_' . $post_id, 'Data de reamintire este obligatorie!', 45);
        return;
    }

    $date = sanitize_text_field($_POST['usm_due_date']);

    if (strtotime($date) < strtotime(date('Y-m-d'))) {
        set_transient('usm_notes_error_' . $post_id, 'Data de reamintire nu poate fi in trecut!', 45);
        return;
    }

    update_post_meta($post_id, '_usm_due_date', $date);
}
add_action('save_post_usm_note', 'usm_notes_save_meta');
```

---

#### Secțiunea 4 — Coloana „Data de reamintire" în lista admin

Am adăugat o coloană suplimentară în lista notițelor din admin, astfel încât data de reamintire să fie vizibilă fără a intra în editorul fiecărei notițe.

```php
function usm_notes_add_column($columns) {
    $columns['usm_due_date'] = 'Data de reamintire';
    return $columns;
}
add_filter('manage_usm_note_posts_columns', 'usm_notes_add_column');

function usm_notes_column_content($column, $post_id) {
    if ($column === 'usm_due_date') {
        $date = get_post_meta($post_id, '_usm_due_date', true);
        echo $date ? esc_html($date) : '—';
    }
}
add_action('manage_usm_note_posts_custom_column', 'usm_notes_column_content', 10, 2);
```

---

#### Secțiunea 5 — Shortcode `[usm_notes]`

Shortcode-ul acceptă doi parametri opționali: `priority` (slug-ul taxonomiei) și `before_date` (dată în format YYYY-MM-DD). Dacă niciunul nu e specificat, afișează toate notițele ordonate după dată. Rezultatul este generat cu `ob_start()` / `ob_get_clean()` pentru a returna HTML în loc să îl afișeze direct.

```php
function usm_notes_shortcode($atts) {
    $atts = shortcode_atts(array(
        'priority'    => '',
        'before_date' => '',
    ), $atts);

    $args = array(
        'post_type'      => 'usm_note',
        'post_status'    => 'publish',
        'posts_per_page' => -1,
        'orderby'        => 'meta_value',
        'meta_key'       => '_usm_due_date',
        'order'          => 'ASC',
    );

    if (!empty($atts['priority'])) {
        $args['tax_query'] = array(
            array(
                'taxonomy' => 'usm_priority',
                'field'    => 'slug',
                'terms'    => sanitize_text_field($atts['priority']),
            ),
        );
    }

    if (!empty($atts['before_date'])) {
        $args['meta_query'] = array(
            array(
                'key'     => '_usm_due_date',
                'value'   => sanitize_text_field($atts['before_date']),
                'compare' => '<=',
                'type'    => 'DATE',
            ),
        );
    }

    $query = new WP_Query($args);

    if (!$query->have_posts()) {
        return '<p class="usm-notes-empty">Nu există notițe cu parametrii specificați.</p>';
    }

    ob_start();
    echo '<div class="usm-notes-list">';
    while ($query->have_posts()) {
        $query->the_post();
        $due_date   = get_post_meta(get_the_ID(), '_usm_due_date', true);
        $priorities = get_the_terms(get_the_ID(), 'usm_priority');
        $priority   = (!empty($priorities) && !is_wp_error($priorities)) ? $priorities[0]->name : '—';
        $slug       = (!empty($priorities) && !is_wp_error($priorities)) ? $priorities[0]->slug : '';
        ?>
        <div class="usm-note-item usm-priority-<?php echo esc_attr($slug); ?>">
            <div class="usm-note-header">
                <h3 class="usm-note-title">
                    <a href="<?php the_permalink(); ?>"><?php the_title(); ?></a>
                </h3>
                <span class="usm-note-priority"><?php echo esc_html($priority); ?></span>
            </div>
            <div class="usm-note-excerpt"><?php the_excerpt(); ?></div>
            <?php if ($due_date) : ?>
                <div class="usm-note-date">Data de reamintire: <strong><?php echo esc_html($due_date); ?></strong></div>
            <?php endif; ?>
        </div>
        <?php
    }
    echo '</div>';
    wp_reset_postdata();

    return ob_get_clean();
}
add_shortcode('usm_notes', 'usm_notes_shortcode');
```

---

#### Secțiunea 6 — Stiluri CSS

```php
function usm_notes_enqueue_styles() {
    wp_enqueue_style(
        'usm-notes-style',
        plugin_dir_url(__FILE__) . 'usm-notes.css',
        array(),
        '1.0'
    );
}
add_action('wp_enqueue_scripts', 'usm_notes_enqueue_styles');
```

---

### `usm-notes.css`

Stilurile colorează bordura stângă a fiecărei notițe în funcție de prioritate: roșu pentru **high**, portocaliu pentru **medium**, verde pentru **low**.

```css
.usm-notes-list {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin: 20px 0;
}

.usm-note-item {
    background: #fff;
    border: 1px solid #ddd;
    border-left: 5px solid #999;
    border-radius: 5px;
    padding: 16px 20px;
}

.usm-note-item.usm-priority-high   { border-left-color: #e74c3c; }
.usm-note-item.usm-priority-medium { border-left-color: #f39c12; }
.usm-note-item.usm-priority-low    { border-left-color: #2ecc71; }

.usm-note-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 8px;
}

.usm-note-title {
    margin: 0;
    font-size: 18px;
}

.usm-note-title a {
    color: #0073aa;
    text-decoration: none;
}

.usm-note-priority {
    font-size: 12px;
    font-weight: bold;
    text-transform: uppercase;
    padding: 3px 10px;
    border-radius: 20px;
    background: #f0f0f0;
    color: #555;
}

.usm-priority-high   .usm-note-priority { background: #fde8e8; color: #c0392b; }
.usm-priority-medium .usm-note-priority { background: #fef3cd; color: #d68910; }
.usm-priority-low    .usm-note-priority { background: #d5f5e3; color: #1e8449; }

.usm-note-excerpt {
    color: #555;
    font-size: 14px;
    margin-bottom: 10px;
    line-height: 1.6;
}

.usm-note-date {
    font-size: 13px;
    color: #777;
}

.usm-notes-empty {
    color: #888;
    font-style: italic;
    padding: 15px;
    background: #f9f9f9;
    border: 1px solid #ddd;
    border-radius: 4px;
}
```

---

## 4. Exemple de utilizare a pluginului

**Pasul 1 — Creare priorităților**

Am mers la **Notite → Prioritati** și am creat trei termeni: `High` (slug: `high`), `Medium` (slug: `medium`), `Low` (slug: `low`).

![](1.png)

**Pasul 2 — Adăugarea notițelor**

Am creat 6 notițe din **Notite → Adauga notita noua**, fiecăreia atribuindu-i o prioritate din panoul lateral și o dată de reamintire din metabox-ul „Data de reamintire".

![](3.png)

**Pasul 3 — Pagina „All Notes"**

Am creat o pagină nouă din **Pages → Add New**, am numit-o „All Notes" și am inserat cele trei shortcode-uri:

```
[usm_notes]
```
Afișează toate notițele, ordonate după dată.

```
[usm_notes priority="high"]
```
Afișează doar notițele cu prioritatea High, cu bordură roșie.

```
[usm_notes before_date="2025-04-30"]
```
Afișează notițele cu data de reamintire anterioară datei de 30 aprilie 2025.
 

![](2.png)

---

## 5. Răspunsuri la întrebările de control

**1. Care este diferența esențială dintre o taxonomie personalizată și un metacâmp? Oferă un exemplu când este mai potrivit să folosești taxonomie și când metadate.**

O **taxonomie** este un sistem de clasificare a postărilor în grupuri/categorii — termenii sunt entități separate în baza de date, pot fi listate, filtrate și au URL-uri proprii. Un **metacâmp** este o pereche cheie-valoare atașată direct unei postări, potrivit pentru date unice, specifice acelei postări.

Este mai potrivit să folosești **taxonomie** când valoarea este repetată la mai multe postări și vrei să poți filtra sau naviga după ea — de exemplu prioritatea unei notițe (High/Medium/Low) sau genul unui film. Este mai potrivit să folosești **metadate** pentru valori unice per postare care nu servesc drept criterii de grupare — de exemplu data de reamintire a unei notițe sau prețul unui produs.

**2. De ce este necesar nonce la salvarea metacâmpurilor și ce se întâmplă dacă nu este verificat?**

Nonce-ul (number used once) este un token de securitate generat de WordPress și inclus în formularul din admin. La salvare, funcția verifică dacă tokenul primit corespunde celui generat pentru acea acțiune și acel utilizator. Fără verificarea nonce-ului, un atacator ar putea construi o cerere malițioasă care să modifice metacâmpurile postărilor prin tehnica CSRF (Cross-Site Request Forgery) — de exemplu printr-un link sau formular ascuns pe un alt site, accesat de un admin autentificat.

**3. Care sunt cei mai importanți parametri ai `register_post_type()` și `register_taxonomy()` pentru frontend și UX?**

Pentru `register_post_type()`:
- `public` — dacă e `false`, CPT-ul nu apare în frontend deloc; esențial pentru a decide vizibilitatea
- `has_archive` — activează o pagină de arhivă automată cu toate postările de acest tip, utilă pentru listare
- `labels` — definesc toate textele din interfața de admin; fără labels corecte, utilizatorul nu înțelege cu ce tip de conținut lucrează

Pentru `register_taxonomy()`:
- `hierarchical` — diferența între categorie (arbore, `true`) și tag (plat, `false`) schimbă complet interfața de selecție din editor
- `public` — controlează dacă taxonomia are URL-uri proprii și apare în frontend
- `show_in_rest` — necesar pentru ca taxonomia să funcționeze în editorul Gutenberg modern

---

## 6. Lista surselor utilizate

- [WordPress Plugin Handbook](https://developer.wordpress.org/plugins/) – documentația oficială pentru dezvoltarea plugin-urilor
- [register_post_type()](https://developer.wordpress.org/reference/functions/register_post_type/) – documentația funcției pentru CPT
- [register_taxonomy()](https://developer.wordpress.org/reference/functions/register_taxonomy/) – documentația funcției pentru taxonomii
- [add_meta_box()](https://developer.wordpress.org/reference/functions/add_meta_box/) – documentația pentru metabox-uri
- [add_shortcode()](https://developer.wordpress.org/reference/functions/add_shortcode/) – documentația pentru shortcode-uri
- [WP_Query](https://developer.wordpress.org/reference/classes/wp_query/) – documentația pentru interogări personalizate

---

## 7. Alte aspecte importante

### Securitate

Pluginul implementează trei niveluri de securitate la salvarea metacâmpurilor: verificarea nonce-ului (protecție CSRF), verificarea `DOING_AUTOSAVE` (evitarea salvărilor nedorite la autosave) și verificarea permisiunilor cu `current_user_can()` (doar utilizatorii cu drepturi pot salva).

### Validarea datei

Validarea `strtotime($date) < strtotime(date('Y-m-d'))` compară timestamp-urile Unix ale celor două date. Dacă data introdusă este anterioară zilei curente, eroarea este stocată cu `set_transient()` și afișată în metabox la reîncărcarea paginii de editare.

### Shortcode și WP_Query

Funcția shortcode folosește `ob_start()` și `ob_get_clean()` deoarece shortcode-urile trebuie să **returneze** HTML, nu să îl afișeze direct cu `echo`. Dacă s-ar folosi `echo`, conținutul ar apărea în altă parte a paginii decât locul shortcode-ului.

### Permalink-uri

După activarea pluginului este necesar să se reseteze permalink-urile din **Settings → Permalinks** (apăsați Save Changes fără a modifica nimic) pentru ca URL-urile CPT-ului și taxonomiei să funcționeze corect.