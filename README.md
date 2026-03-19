# UltimoParcial.readme

SELECT id, nombre, correo, telefono FROM Clientes;


SELECT p.id AS pedido_id,
       p.fecha,
       p.total,
       (SELECT nombre FROM Clientes WHERE id = p.cliente_id) AS cliente
FROM Pedidos p
ORDER BY p.id;


SELECT dp.pedido_id,
       (SELECT nombre FROM Productos WHERE id = dp.producto_id) AS producto,
       dp.cantidad,
       dp.subtotal
FROM Detalles_Pedido dp
ORDER BY dp.pedido_id;
