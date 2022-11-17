Welcome to the angular-phonecat wiki!
### generate a table ###
`<table>      
      <tr>
        <th ng-repeat="i in [0, 1, 2, 3, 4, 5, 6, 7, 8]">{{i}}</th>
      </tr>
      <tr ng-repeat="i in [1, 2, 3, 4, 5, 6, 7, 8]">
        <th >{{i}}</th>
        <td ng-repeat="a in [0, 1, 2, 3, 4, 5, 6, 7]">{{(i )* (a + 1)}}</td>
      </tr>
    </table>
`