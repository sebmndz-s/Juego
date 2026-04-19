#include <stdio.h>
#include <allegro5\allegro5.h>
#include <allegro5\allegro_primitives.h>
int main (void)
{
    ALLEGRO_DISPLAY *vent;
    ALLEGRO_COLOR cFondo, cFigura, cLinea;
    int inicio = 1;
    if(!al_init())
    {
        printf("No se puedo inciar allegro ");
        inicio = 0;
    }
    if(!al_init_primitives_addon())
    {
        printf("No se iniciaron las primitivas");
        inicio = 0;
    }
    if(inicio==1) 
    {
        vent = al_create_display(600, 600);
        al_set_window_title(vent, "Figuras primitivas");
        cFondo=al_map_rgb(255, 255, 255);
        cFigura=al_map_rgb(0,0,255);
        cLinea=al_map_rgb(0,255,0);
        al_clear_to_color(cFondo);
        al_flip_display();
        al_draw_line(200,100,400,300,cFigura,4);
        al_draw_triangle(300,200,200,300,400,350,cLinea,3);
        al_draw_filled_triangle(300,200,200,300,400,350,cFigura);
        al_draw_rectangle(100,350,200,450,cLinea,4);
        al_draw_filled_rectangle(100,350,200,450,cFigura);
        al_draw_rounded_rectangle(400,350,500,450,20,30,cLinea,6);
        al_draw_filled_rounded_rectangle(400,350,500,450,20,30,cFigura);
        al_draw_ellipse(500,200,50,100,cLinea,7);
        al_draw_filled_ellipse(500,200,50,100,cFigura);
        al_draw_circle(350,150,50,cLinea,7);
        al_draw_filled_circle(350,150,50,cFigura);
        al_flip_display();
        getchar();
        al_destroy_display(vent);
        printf("Ventana cerrada");
    }
    return 0;
}
